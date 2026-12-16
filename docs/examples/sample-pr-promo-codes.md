# feat(promo): apply percentage codes at checkout

> A sample for the session. This is the PR template from `.github/pull_request_template.md`,
> filled in for the promo code change used on the slides. The change itself is not in this repo,
> so the outputs below are examples of what you would paste.

## What changed?

- `POST /api/bookings/{id}/promo?code=` applies a percentage promo code to a pending booking.
- New `promo_code` table. `code` is UNIQUE.
- `PromoService.applyPromo` does the maths in `BigDecimal`, scale 2, `HALF_EVEN`.
- A code that is unknown, expired or used up returns a `ProblemDetail`. The total does not change.

## Why?

Product wants a promo code at checkout for Friday shows. Finance agreed 15% off the booking
total, rounded to 2 decimal places. Today there is no way to apply a discount at checkout.

Ticket #231 has more. You do not need it to review this.

## Verification evidence

- Linting / formatting: clean. The CI lint job is green on the last commit.
- Secrets / sensitive-data scan: clean. No email or name is logged.
- Static / AI self-review: reviewed the diff against `AGENTS.md` with an agent. Two findings,
  both fixed: the promo row was not locked, and the unknown-code path returned 200.
- If not verified, share why: Not applicable. All three were run.

## Test evidence

- Unit tests: `PromoServiceTest`, 3 tests, all pass. Each one fails if the change is reverted.

  ```text
  [INFO] Running com.cinebook.promo.PromoServiceTest
  [INFO]   fifteenPercentOff_roundsHalfEven            249.50 -> 212.08
  [INFO]   expiredCode_isRejected_totalStays           249.50 -> 249.50
  [INFO]   lastUse_twoRequests_oneGetsDiscount         1 discounted, 1 rejected
  [INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
  ```

- Integration / contract tests: `PromoApiTest` covers the request and response below.

  Acceptance: a valid code takes 15% off.

  ```http
  POST /api/bookings/100/promo?code=FRIDAY15
  X-User-Id: 1
  ```

  ```json
  HTTP/1.1 200 OK

  {
    "id": 100,
    "showtimeId": 42,
    "seatNumbers": ["A1"],
    "total": 212.08,
    "status": "PENDING",
    "paymentReference": null
  }
  ```

  Acceptance: an expired code is rejected and the total stays.

  ```http
  POST /api/bookings/100/promo?code=SUMMER10
  X-User-Id: 1
  ```

  ```json
  HTTP/1.1 422 Unprocessable Content
  Content-Type: application/problem+json

  {
    "title": "Promo code expired",
    "status": 422,
    "detail": "Promo code SUMMER10 expired on 2026-09-30."
  }
  ```

  The existing fields of the booking response are unchanged. `seatNumbers` keeps its name.

- End-to-end / manual tests: ran the two calls above against a local build with `curl`.
- Screenshots or recordings: Not applicable. No UI in this PR.
- If not tested, share why: Not applicable.

## Linked PRs and merge order

None. This PR stands alone.

The booking summary endpoint for the "My tickets" page is a separate PR. It does not block
this one.

## Reviewer notes

- **Start at** `PromoService.applyPromo`.
- **Customer.** Sees the new total on the booking. A rejected code shows the message from the
  `ProblemDetail`.
- **Frontend.** One new endpoint. No existing field is renamed or removed. The web PR for the
  promo box can merge after this one.
- **Support.** A rejected code is logged with the booking id and the reason. No email, no name.
- **DBA.** One new table, `promo_code`. No change to existing tables, so the migration is
  additive.
- **Risk.** Two requests on the last use of a code. The promo row is locked for the update, and
  `lastUse_twoRequests_oneGetsDiscount` covers it.
- **How to undo.** Revert the PR. The `promo_code` table is new and nothing else reads it, so
  it can stay until the next cleanup.

## Checklist

- [x] Repo checks pass locally after the last change.
- [x] Each acceptance criterion has a test that fails without this change. A bug fix has a
      regression test that reproduces the bug.
- [x] No secrets, tokens or personal data in code, tests, logs or fixtures.
- [x] Docs, ADR or OpenAPI updated where behaviour or a contract changed.
- [x] Any new config, env var or feature flag is named above, with its default, and applied in the
      target environments. Not applicable: no new config.
- [x] Scoped to one change, with no unrelated files.
- [x] AI-assisted changes are read, understood and owned by the author.

### Backend

- [x] Errors go through `ProblemDetail`. No sensitive value is logged.
- [x] A new or changed table: the migration is additive for a rolling deploy.
- [x] Authentication and authorization verified at the correct boundaries. The booking is loaded
      with `findByIdAndUserId`.
- [x] Input validated at the API layer; business constraints enforced in the service layer.
- [x] Unit tests for services do not use `@SpringBootTest`.

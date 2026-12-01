# Day 13 — Assessment: Technically Deep Edge Cases and Test Summary Report

**Programme:** RoBenDevs QA Engineer Internship — 14-Day Foundation Programme  
**Assignment (page 18):** For a sample payment or booking flow, find at least ten technically deep edge cases across concurrency, caching, integrations, failure and permissions. Test as many as possible and write a test summary report.  
**Tester:** MD Morshed Jaman  
**Date:** ____ December 2026  
**Previous notes:** [01 — Basic](01-qa-basic.md) · [02 — Intermediate](02-qa-intermediate.md) · [03 — Advanced](03-qa-advanced.md)

> **Execution status:** fill in every **Actual** and **Status** cell from your own runs. Do not mark PASS/FAIL without evidence.

---

## 1. System under test

| Item | Detail |
| --- | --- |
| Application | **Restful-Booker**, a public practice booking API built for testers |
| Base URL | `https://restful-booker.herokuapp.com` |
| API docs | https://restful-booker.herokuapp.com/apidoc/index.html |
| Flow tested | Authenticate → create booking → read → update → partial update → delete |
| Auth | `POST /auth` returns a token, sent as `Cookie: token=<token>`; Basic auth also accepted for update/delete (credentials published in the API docs) |
| Tools | curl (Git Bash), Postman, Chrome DevTools |
| Environment | Public shared demo; data resets periodically; no SLA |

**Why this app:** it is a booking flow with auth, create, update and delete, and testers are permitted to practise on it. There is no payment gateway, so payment-specific cases from the Intermediate notes (duplicate webhooks, gateway timeout) are listed under *Out of scope*.

### Setup (run once in Git Bash)

```bash
BASE=https://restful-booker.herokuapp.com

# Get a token
TOKEN=$(curl -s -X POST $BASE/auth -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"password123"}' | sed 's/.*"token":"\([^"]*\)".*/\1/')
echo "TOKEN=$TOKEN"

# Create one booking to use in later tests
BODY='{"firstname":"Morshed","lastname":"QA","totalprice":150,"depositpaid":true,
"bookingdates":{"checkin":"2026-12-10","checkout":"2026-12-12"},"additionalneeds":"Breakfast"}'
ID=$(curl -s -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d "$BODY" | sed 's/.*"bookingid":\([0-9]*\).*/\1/')
echo "ID=$ID"
```

Add `-i` to any curl command to see status code and headers. Save outputs as evidence.

---

## 2. Edge case inventory (16 cases, 5 areas)

| ID | Area | Edge case | Why it is technically deep |
| --- | --- | --- | --- |
| EC-01 | Concurrency | Same booking POSTed twice at the same time | No idempotency key → duplicate reservations |
| EC-02 | Concurrency | Two PUTs on the same booking at the same time | Lost update; no version/conflict check |
| EC-03 | Concurrency | PUT and DELETE race on the same booking | Update on a deleted record; unclear final state |
| EC-04 | Caching | GET immediately after PUT | Stale read after update |
| EC-05 | Caching | Cache headers on booking GET | Personal booking data cached by browser/proxy |
| EC-06 | Caching / session | Token reused much later, after delete, or by another client | No expiry or revocation → session never ends |
| EC-07 | Integrations | Request and response in XML vs JSON (`Accept` / `Content-Type`) | Contract mismatch between consumers |
| EC-08 | Integrations | Wrong `Content-Type` header with a valid JSON body | Server trusts header vs body inconsistently |
| EC-09 | Integrations | Client timeout on a slow (cold-start) server | Request may still be processed → unknown state, retry duplicates |
| EC-10 | Failure | Malformed JSON body | Should be 4xx, not 500 with internal details |
| EC-11 | Failure | Required field missing | Validation vs server crash |
| EC-12 | Failure | Checkout before checkin; negative price; invalid date | Business-rule validation missing |
| EC-13 | Failure | Non-existent or non-numeric booking ID | Correct 404 / 400, no stack trace |
| EC-14 | Permissions | PUT/PATCH/DELETE with no token | Unauthenticated write |
| EC-15 | Permissions | Forged, expired-looking or wrong-format token | Token validation |
| EC-16 | Permissions | Booking created by "user A" changed by anyone with a token | No ownership check (horizontal access) |

---

## 3. Test cases and commands

### Concurrency

**EC-01 — Double submission of the same booking**
```bash
for i in 1 2; do curl -s -X POST $BASE/booking -H "Content-Type: application/json" \
  -H "Accept: application/json" -d "$BODY" & done; wait
```
- **Expected (good practice):** one booking, or a duplicate detected.
- **Actual:** __________ (two different `bookingid` values?)
- **Status:** ____ · **Evidence:** ____

**EC-02 — Concurrent updates (lost update)**
```bash
curl -s -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" -H "Accept: application/json" \
  -H "Cookie: token=$TOKEN" -d '{"firstname":"UserA"}' &
curl -s -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" -H "Accept: application/json" \
  -H "Cookie: token=$TOKEN" -d '{"lastname":"UserB"}' &
wait; curl -s $BASE/booking/$ID -H "Accept: application/json"
```
- **Expected:** both independent changes kept, or a 409 conflict for the stale write.
- **Actual:** __________ · **Status:** ____

**EC-03 — PUT vs DELETE race**
```bash
curl -s -o /dev/null -w "PATCH %{http_code}\n" -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" \
  -H "Cookie: token=$TOKEN" -d '{"additionalneeds":"Late checkout"}' &
curl -s -o /dev/null -w "DELETE %{http_code}\n" -X DELETE $BASE/booking/$ID -H "Cookie: token=$TOKEN" &
wait; curl -s -o /dev/null -w "GET %{http_code}\n" $BASE/booking/$ID
```
- **Expected:** a consistent final state; an update on a deleted booking does not recreate it.
- **Actual:** __________ · **Status:** ____  
- *Create a new `$ID` (setup step) before continuing.*

### Caching and session

**EC-04 — Stale read after update**
```bash
curl -s -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" -H "Cookie: token=$TOKEN" \
  -d '{"totalprice":999}' > /dev/null
curl -s $BASE/booking/$ID -H "Accept: application/json"
```
- **Expected:** GET shows `totalprice: 999` immediately.
- **Actual:** __________ · **Status:** ____

**EC-05 — Cache headers on personal booking data**
```bash
curl -s -i $BASE/booking/$ID -H "Accept: application/json" | grep -iE "cache-control|etag|expires|pragma"
```
- **Expected:** `Cache-Control: no-store` or `private` for personal data.
- **Actual:** __________ · **Status:** ____ (record as an observation/risk if absent)

**EC-06 — Token reuse and revocation**
- Reuse `$TOKEN` after 1 hour, after deleting a booking, and from a second machine/Postman.
```bash
curl -s -o /dev/null -w "%{http_code}\n" -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" \
  -H "Cookie: token=$TOKEN" -d '{"firstname":"Later"}'
```
- **Expected:** a documented expiry; there is no logout endpoint, so note the risk.
- **Actual:** __________ · **Status:** ____

### Integrations

**EC-07 — XML vs JSON contract**
```bash
curl -s -i $BASE/booking/$ID -H "Accept: application/xml"
curl -s -i $BASE/booking/$ID -H "Accept: application/json"
```
- **Expected:** same data in both formats, correct `Content-Type` in each response.
- **Actual:** __________ · **Status:** ____

**EC-08 — Wrong Content-Type with JSON body**
```bash
curl -s -i -X POST $BASE/booking -H "Content-Type: text/plain" -H "Accept: application/json" -d "$BODY"
```
- **Expected:** 415 Unsupported Media Type or 400; never a half-created booking.
- **Actual:** __________ · **Status:** ____

**EC-09 — Client timeout on a slow server**
```bash
curl -s -m 1 -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" -d "$BODY"
echo "exit=$?"   # 28 = timed out on the client side
```
- Then search for the booking: `curl -s "$BASE/booking?firstname=Morshed&lastname=QA"`
- **Expected:** the client cannot know if the booking exists; the API offers a way to check before retrying.
- **Actual:** __________ (was it created despite the timeout?) · **Status:** ____

### Failure handling

**EC-10 — Malformed JSON**
```bash
curl -s -i -X POST $BASE/booking -H "Content-Type: application/json" -d '{"firstname":"A",'
```
- **Expected:** 400 with a clear message; no stack trace.
- **Actual:** __________ · **Status:** ____

**EC-11 — Missing required field**
```bash
curl -s -i -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"lastname":"QA","totalprice":100,"depositpaid":true,"bookingdates":{"checkin":"2026-12-10","checkout":"2026-12-12"}}'
```
- **Expected:** 400 naming `firstname`; not 500.
- **Actual:** __________ · **Status:** ____

**EC-12 — Business-rule validation**
```bash
# checkout before checkin
curl -s -i -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"firstname":"A","lastname":"B","totalprice":100,"depositpaid":true,"bookingdates":{"checkin":"2026-12-12","checkout":"2026-12-10"}}'
# negative price
curl -s -i -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"firstname":"A","lastname":"B","totalprice":-50,"depositpaid":true,"bookingdates":{"checkin":"2026-12-10","checkout":"2026-12-12"}}'
# impossible date
curl -s -i -X POST $BASE/booking -H "Content-Type: application/json" -H "Accept: application/json" \
  -d '{"firstname":"A","lastname":"B","totalprice":100,"depositpaid":true,"bookingdates":{"checkin":"2026-02-30","checkout":"2026-03-02"}}'
```
- **Expected:** each rejected with 400.
- **Actual:** __________ · **Status:** ____

**EC-13 — Invalid booking IDs**
```bash
for id in 999999999 abc -1 0; do curl -s -o /dev/null -w "$id -> %{http_code}\n" $BASE/booking/$id; done
```
- **Expected:** 404 (or 400 for non-numeric); no stack trace.
- **Actual:** __________ · **Status:** ____

### Permissions

**EC-14 — Write without authentication**
```bash
curl -s -o /dev/null -w "PUT %{http_code}\n" -X PUT $BASE/booking/$ID -H "Content-Type: application/json" -d "$BODY"
curl -s -o /dev/null -w "PATCH %{http_code}\n" -X PATCH $BASE/booking/$ID -H "Content-Type: application/json" -d '{"firstname":"X"}'
curl -s -o /dev/null -w "DELETE %{http_code}\n" -X DELETE $BASE/booking/$ID
curl -s $BASE/booking/$ID -H "Accept: application/json"   # confirm unchanged
```
- **Expected:** 401/403 for all three; booking unchanged.
- **Actual:** __________ · **Status:** ____

**EC-15 — Forged or malformed token**
```bash
for t in "abc123" "" "$TOKEN-tampered" "' OR '1'='1"; do
  curl -s -o /dev/null -w "[$t] -> %{http_code}\n" -X PATCH $BASE/booking/$ID \
    -H "Content-Type: application/json" -H "Cookie: token=$t" -d '{"firstname":"Forged"}'
done
```
- **Expected:** all rejected (403); no 500.
- **Actual:** __________ · **Status:** ____

**EC-16 — No ownership check**
- Create a booking as "user A" (no token needed to create). Get a separate token in Postman ("user B") and update A's booking.
- **Expected in a real product:** only the owner or an authorised admin can change it.
- **Actual:** __________ · **Status:** ____ (Restful-Booker has a single admin login; record as a design risk)

---

## 4. Execution results

| ID | Area | Expected | Actual | Status | Severity | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| EC-01 | Concurrency | One booking / duplicate detected | | | | |
| EC-02 | Concurrency | Both changes kept or 409 | | | | |
| EC-03 | Concurrency | Consistent final state | | | | |
| EC-04 | Caching | Fresh data after update | | | | |
| EC-05 | Caching | `no-store`/`private` | | | | |
| EC-06 | Session | Token expires / revocable | | | | |
| EC-07 | Integration | Same data in XML and JSON | | | | |
| EC-08 | Integration | 415/400, nothing created | | | | |
| EC-09 | Integration | State checkable after timeout | | | | |
| EC-10 | Failure | 400, no stack trace | | | | |
| EC-11 | Failure | 400 naming field | | | | |
| EC-12 | Failure | Invalid data rejected | | | | |
| EC-13 | Failure | 404/400 | | | | |
| EC-14 | Permissions | 401/403, unchanged | | | | |
| EC-15 | Permissions | 403, no 500 | | | | |
| EC-16 | Permissions | Ownership enforced | | | | |

**Status values:** PASS · FAIL · BLOCKED · NOT RUN · OBSERVATION (risk noted, no clear requirement).  
**Severity (for FAIL):** Critical · High · Medium · Low.

---

## 5. Test summary report

### 5.1 Overview

| Item | Value |
| --- | --- |
| Application / version | Restful-Booker public demo (no version exposed) |
| Environment | Public shared Heroku instance |
| Test dates | ____ |
| Tester | MD Morshed Jaman |
| Test approach | Manual API testing with curl and Postman; concurrency simulated with parallel requests |

### 5.2 Scope

**In scope:** auth, create, read, update, partial update and delete booking; concurrency, caching/session, integration contract, failure handling, permissions.

**Out of scope (and why):**
- Payment gateway, webhooks, email/SMS: not present in the app (see Intermediate notes TC-INT-01..03 for designs).
- Load and stress: shared public service, not approved for load (Day 12 rule).
- UI: the API is the system under test.

### 5.3 Results

| Planned | Executed | Passed | Failed | Blocked | Not run | Observations |
| --- | --- | --- | --- | --- | --- | --- |
| 16 | | | | | | |

### 5.4 Defects found

| Bug ID / Jira | Edge case | Summary | Severity | Status |
| --- | --- | --- | --- | --- |
| | | | | |

Write each bug with: title, environment, steps (the curl command), expected, actual, evidence (status code and body).

### 5.5 Risks and coverage gaps

- Public demo data resets and is shared with other testers, so results can be affected by other users.
- Concurrency was simulated with two parallel requests; exact timing is not guaranteed and a pass does not prove the race cannot happen.
- No server logs or database access, so only API-visible behaviour was verified.
- Single admin account, so true multi-user ownership could not be tested.

### 5.6 Release recommendation

> **Recommendation:** ☐ Go · ☐ Go with known issues · ☐ No-go  
> **Reason:** ____ (base this on the number and severity of failed cases, especially permissions and validation)

### 5.7 Sign-off

| Role | Name | Date |
| --- | --- | --- |
| Tester | MD Morshed Jaman | |
| Reviewer (Senior QA) | | |

---

## References

- RoBenDevs QA Engineer Internship — 14-Day Foundation Programme, Day 13, pages 17–18.
- [Restful-Booker API documentation](https://restful-booker.herokuapp.com/apidoc/index.html)
- [MDN — HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [MDN — Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)

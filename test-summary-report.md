# Test Summary Report: Restful-Booker API

Prepared by: Syed Mohammad Noman
Date: 2026-12-28
Tool: Postman

## 1. Overview
I tested the Restful-Booker demo API with Postman. I covered the health check, login, and all the main booking requests (list, filter, create, get, update, partial update, delete). I also tested wrong input and requests without a token.

## 2. Results
| | Count |
|---|---|
| API test cases | 14 |
| Passed | 13 |
| Failed | 1 |
| Not run | 0 |

The Postman collection has 36 checks (assertions) in total. In the Collection Runner, 35 passed and 1 failed. The failed check belongs to test case API-012. The run result is in [`screenshots/collection-run.png`](screenshots/collection-run.png).

## 3. Results by area
| Area | Test cases | Passed | Failed |
|---|---|---|---|
| Health check | 1 | 1 | 0 |
| Login and token | 2 | 2 | 0 |
| Bookings | 11 | 10 | 1 |

## 4. Bug found
| Bug ID | Title | Severity | Status |
|---|---|---|---|
| [BUG-001](bug-reports/BUG-001.md) | Creating a booking without firstname returns 500 instead of 400 | Major | Open |

## 5. What I noticed
- **Wrong password returns 200.** When I log in with a wrong password, the API returns status 200 and the message "Bad credentials". I would expect 401 here. I did not report this as a bug because it is how this API works, and my test expects it, but I think it is worth knowing. See [`screenshots/wrong-password-returns-200.png`](screenshots/wrong-password-returns-200.png).
- **Delete returns 201.** A successful delete returned 201, which is unusual. I would expect 200 or 204.
- **Token and data seem to expire.** When I ran the requests slowly one by one, the requests with a token returned 403. I think the demo server resets its data after a few minutes. When I ran the whole collection in one go, everything worked. So I recommend running the collection with the Collection Runner.
- Requests without a token (update without token) were correctly rejected with 403.
- Asking for a booking that does not exist, or one that was deleted, correctly returned 404.

## 6. Conclusion
The main booking features work as expected: create, read, update, partial update and delete, and the token check protects the update and delete requests. The one real problem is how the API handles invalid input: it returns 500 instead of a clear 400. If I had more time, I would test more wrong inputs (wrong data types, empty values, very long text) and more filter options.

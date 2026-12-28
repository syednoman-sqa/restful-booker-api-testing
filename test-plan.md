# Test Plan: Restful-Booker API

## 1. About this document
This is the plan for the API testing I did on Restful-Booker, a public demo API for a hotel booking service. I did it as a practice project.

## 2. What I am testing
- Name: Restful-Booker
- Base URL: https://restful-booker.herokuapp.com
- Type: REST API (JSON)

## 3. Scope
**In scope**
- `GET /ping`
- `POST /auth` (create token)
- `GET /booking` (list and filter)
- `GET /booking/{id}`
- `POST /booking`
- `PUT /booking/{id}` and `PATCH /booking/{id}`
- `DELETE /booking/{id}`

**Out of scope**
- Load and security testing
- UI testing

## 4. Types of testing
- Functional testing of every endpoint
- Negative testing (wrong password, missing field, booking that does not exist)
- Authorization checks (requests with and without a token)
- Response checks: status code, body fields and response time

## 5. Test environment
| Item | Details |
|---|---|
| Tool | Postman desktop app |
| Environment variables | `baseUrl`, `token`, `bookingId` |
| Login used | The admin login given in the API documentation |
| Test data | A booking for "Noman Tester" created by my own tests |

## 6. How I tested
1. Read the API documentation and list the endpoints.
2. Write API test cases in a spreadsheet, with the expected status code and result.
3. Build the requests in Postman and add test scripts.
4. Run each request by hand, then run the whole collection with the Collection Runner.
5. Write the actual result and Pass or Fail for each test case.
6. Write a bug report for every failure.
7. Write a summary report.

## 7. When testing is done
All 14 test cases are run, every failure has a bug report, and the summary report is written.

## 8. Bug severity
| Severity | Meaning |
|---|---|
| Critical | The API is unusable or data is lost |
| Major | An important behaviour is wrong |
| Minor | A small problem with a workaround |
| Trivial | Wording or cosmetic issue |

## 9. What I deliver
Test plan, API test cases, Postman collection and environment, bug report and a test summary report.

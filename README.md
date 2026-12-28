# Restful-Booker API Testing

I tested the demo hotel booking API [Restful-Booker](https://restful-booker.herokuapp.com) with Postman. I wrote API test cases, built a Postman collection with test scripts, ran it, and reported the problem I found. I did this project to practice API testing.

## What I tested
- Health check (`/ping`)
- Login and token (`/auth`) with a correct and a wrong password
- Bookings (`/booking`): list, filter, create, get one, update (PUT), partial update (PATCH) and delete
- Access control: updating a booking without a token
- Wrong input: a booking with a missing field, and a booking that does not exist

## Results
- API test cases: **14** (13 passed, 1 failed)
- Checks inside the Postman collection: **36** (35 passed, 1 failed)
- Bugs reported: **1**

I also noted one behaviour that is not a bug but looked odd to me: a wrong password returns status 200 with the message "Bad credentials". More details are in the summary report.

## What is in this repo
| File or folder | What it is |
|---|---|
| [`test-plan.md`](test-plan.md) | What I planned to test and how |
| [`api-test-cases.csv`](api-test-cases.csv) | The 14 API test cases with expected and actual results |
| [`postman/`](postman/) | The Postman collection and environment |
| [`bug-reports/`](bug-reports/) | The bug report |
| [`screenshots/`](screenshots/) | Collection run result and bug evidence |
| [`test-summary-report.md`](test-summary-report.md) | Final numbers, observations and conclusion |

## Bug found
| ID | Title | Severity |
|---|---|---|
| [BUG-001](bug-reports/BUG-001.md) | Creating a booking without firstname returns 500 instead of 400 | Major |

## How to run the collection
1. Install [Postman](https://www.postman.com/downloads/).
2. Import both files from the `postman` folder.
3. Select the environment **Restful-Booker (Production)** at the top right.
4. Right-click the collection, choose **Run collection**, and click **Run**.

Please run the whole collection in one go. When I sent the requests slowly one by one, the requests with a token started to return 403. I think the demo server removes tokens and bookings after a few minutes. Running everything together with the Collection Runner fixed this.

## What each request checks
- Status code
- Fields in the response body
- Response time
- The token and the booking id are saved in variables, so the next requests can use them

## Tools
Postman, Google Sheets, Git and GitHub

## Author
Syed Mohammad Noman

# Bug reports

[Русская версия](README.ru.md)

Bug reports that I wrote while testing a training online shop, https://demoshopping.ru (a demo stand). The defects are logged in two trackers: YouTrack and Jira.

## YouTrack (project SUNRISE)

Each report is a PDF export of the issue with screenshots attached. The PDF files are in Russian, because the application interface is in Russian. English titles are given in the table. English write-ups of the three most important reports (SUN1-11, SUN1-13, SUN1-14): [youtrack/youtrack-bugs.md](youtrack/youtrack-bugs.md).

| ID | Title | Priority | File |
|---|---|---|---|
| SUN1-9 | Currency mismatch when moving from the Cart to the Payment screen | Major | [PDF](youtrack/SUN1-9.pdf) |
| SUN1-10 | No format validation of the Email field on the checkout screen | Normal | [PDF](youtrack/SUN1-10.pdf) |
| SUN1-11 | "Insufficient funds" error when paying with PayPal if the order total equals the account balance | Critical | [PDF](youtrack/SUN1-11.pdf) |
| SUN1-12 | "Insufficient funds" error when paying by bank card if the order total equals the card balance | Major | [PDF](youtrack/SUN1-12.pdf) |
| SUN1-13 | Uncaught TypeError in app.js when submitting the order form with empty fields | Critical | [PDF](youtrack/SUN1-13.pdf) |
| SUN1-14 | Network error 404 (AxiosError) when the product quantity in the Cart is set to 0 | Critical | [PDF](youtrack/SUN1-14.pdf) |

## Jira (project Scrum)

Five defects in registration, access rights and catalog filtering. Full descriptions in English: [jira/jira-bugs.md](jira/jira-bugs.md).

| ID | Title |
|---|---|
| SCRUM-1 | Registration accepts a login that is too short |
| SCRUM-2 | Registration accepts a login that is too long |
| SCRUM-3 | Registration accepts a password that is too short |
| SCRUM-4 | Unauthorized user can open "Order history" |
| SCRUM-5 | Category filter "Watches" is not applied |

## How the reports are written

Every report has steps to reproduce, an actual result and an expected result. For interface defects, screenshots are attached. For script and network errors, the text from the browser console is included.

> These are training works. The application under test is a demo stand.

# Screen Inventory: ParaBank

**Project:** banking-qa-project
/n
**App under test:** ParaBank (public demo, check the URL is still online)
/n
**Date explored:** YYYY-MM-DD
/n
**Browser:** Chrome (version: )
/n
**Test data:** fake data only (never use real personal or banking details)
/n
---

## How to use this file

1. Use the app by hand, one screen at a time.
2. Add one row per screen in the table below.
3. Save a screenshot of each screen in `docs/screenshots/` and name it like `01-register.png`.
4. In "Things I noticed", write questions and oddities. These become test ideas in Week 2.
5. Do not worry about being perfect. Tidy notes are enough.

---

## 1. Screen list

| # | Screen name | URL or menu path | Purpose | Screenshot file |
|---|---|---|---|---|
| 1 | Home / Login | | | `01-login.png` |
| 2 | Register | | | `02-register.png` |
| 3 | Accounts Overview | | | `03-accounts-overview.png` |
| 4 | Open New Account | | | `04-open-account.png` |
| 5 | Transfer Funds | | | `05-transfer.png` |
| 6 | Bill Pay | | | `06-bill-pay.png` |
| 7 | Find Transactions | | | `07-find-transactions.png` |
| 8 | Update Contact Info | | | `08-update-contact.png` |
| 9 | Request Loan | | | `09-request-loan.png` |
| 10 | Account Activity | | | `10-account-activity.png` |
| 11 | Log Out | | | `11-logout.png` |
| | (add any extra screens you find) | | | |

---

## 2. Fields and actions per screen

Copy this block once for every screen in the list above.

### Screen: ________________

**Purpose:**

**Fields and buttons**

| Field / button | Type (text, number, dropdown, button) | Required? | Accepts / limits | Notes |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

**What happens next**
- On success:
- On error (try bad input and note the message):

**Things I noticed** (questions, oddities, possible bugs)
-
-

---

## 3. Main journeys I found

Write each journey as a short chain of screens. Use this on Friday to draw your flow diagram.

- Register: Home, Register, Accounts Overview
- Login: Home, Login, Accounts Overview
- Transfer funds: Accounts Overview, Transfer Funds, Confirmation
- Bill pay: ____________________
- Find transactions: ____________________
- Request loan: ____________________
- (add more)

---

## 4. Questions to answer later in testing

Collect everything you were unsure about. Examples: What is the minimum or maximum transfer amount? Is there a limit on bill payments? Does the balance update immediately?

-
-
-

---

## 5. Ideas for user stories (use on Saturday)

Format: As a ____ , I want to ____ , so that ____ .

1.
2.
3.

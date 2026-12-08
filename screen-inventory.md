# Screen Inventory: ParaBank

**Project:** banking-qa-project

**App under test:** ParaBank (public demo, [https://parabank.parasoft.com/parabank/index.htm;])

**Date explored:** 2026-12-02

**Browser:** Google Chrome (Version 158.0.8127.88 (Official Build) (64-bit) )

**Test data:** 

            Username: PerfTest1
          
            Passowrd: @Password
                         
            Account Number: 28218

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
| 1 | Landing Page | https://parabank.parasoft.com/parabank/index.htm | Accessing Website | `00_Landing_Page_Screenshot_04Dec2026.png` |
| 2 | Home / Login | https://parabank.parasoft.com/parabank/index.htm?ConnType=JDBC | Signing In| `01_LoginPage_Screenshot_04Dec2026.png` |
| 3 | Register | https://parabank.parasoft.com/parabank/register.htm | Create new customer | `02_Register_Screenshort_02Dec2026.png` |
| 4 | Accounts Overview | https://parabank.parasoft.com/parabank/overview.htm | Acessing Balances | `03_Accounts_Overview_Screenshot_02_Dec2026.png` |
| 5 | Open New Account |https://parabank.parasoft.com/parabank/openaccount.htm | Add checking or savings | `04_Open_New_Account__Screenshort_02Dec2026.png` |
| 6 | Transfer Funds | https://parabank.parasoft.com/parabank/transfer.htm | Move money between accounts | `05_Transfer_funds__Screenshort_02Dec2026.png` |
| 7 | Bill Pay | https://parabank.parasoft.com/parabank/billpay.htm | Pay Bills | `06_Bill_Payment_Service_Screenshort_02Dec2026.png` |
| 8 | Find Transactions | https://parabank.parasoft.com/parabank/findtrans.htm | Track Transactions' statuses | `07_Find_transaction_By_Date_Screenshort_02Dec2026.png` |
| 9 | Update Contact Info | https://parabank.parasoft.com/parabank/updateprofile.htm | Update Profile Details | `08_Update_Contact_Info_Screenshort_02Dec2026.png` |
| 10 | Request Loan | https://parabank.parasoft.com/parabank/requestloan.htm | Make Loan Requests | `09_RequestLoan_Screenshort_02Dec2026.png` |
| 11 | Account Activity |https://parabank.parasoft.com/parabank/activity.htm?id=28218 | Access an Account | `10-account-activity.png` |
| 12 | Log Out | https://parabank.parasoft.com/parabank/index.htm?ConnType=JDBC | Exit Account | `01_LoginPage_Screenshot_04Dec2026.png` |
| | (add any extra screens you find) | | | |

---

## 2. Fields and actions per screen

Copy this block once for every screen in the list above.

### Screen: Landing Page

**Purpose:** It is the website/Application page that grants us assurance of interacting with the desired website.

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
### Screen: 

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

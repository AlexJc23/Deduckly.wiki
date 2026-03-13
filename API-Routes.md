# Deductly API Routes

This document defines the backend API routes for the Deductly platform.

All protected routes require authentication via JWT.

---

# Authentication

### Register

Create a new user account.

POST /auth/register

Body

* email
* password
* state
* filing_status

---

### Login

Authenticate a user and return access token.

POST /auth/login

Body

* email
* password

Response

* access_token
* refresh_token

---

### Refresh Token

Generate a new access token.

POST /auth/refresh

---

### Logout

Invalidate refresh token.

POST /auth/logout

---

### Forgot Password

POST /auth/forgot-password

Body

* email

---

### Reset Password

POST /auth/reset-password

Body

* token
* new_password

---

# OAuth

### OAuth Login

Login using a third-party provider.

POST /auth/oauth

Body

* provider
* oauth_token

---

# Two Factor Authentication

### Enable 2FA

POST /2fa/enable

Returns QR code and secret.

---

### Verify 2FA Setup

POST /2fa/verify

Body

* otp_code

---

### Disable 2FA

POST /2fa/disable

---

# User

### Get Current User

GET /users/me

---

### Update Profile

PUT /users/me

Body

* state
* filing_status

---

### Delete Account

DELETE /users/me

---

# Trips (Mileage Tracking)

### Create Trip

POST /trips

Body

* trip_date
* start_time
* end_time
* distance_miles
* start_lat
* start_lng
* end_lat
* end_lng
* platform
* purpose
* category

---

### Get Active Trip

GET /trips/active

Returns currently active trip if one exists.

---

### Get Trips

GET /trips

Query Parameters

Filtering

* day (YYYY-MM-DD)
* month (YYYY-MM)
* year (YYYY)
* start_date
* end_date
* platform
* category

Pagination

* limit
* offset

Sorting

* sort
* order (asc or desc)

Examples

GET /trips?day=2026-03-12
GET /trips?month=2026-03
GET /trips?year=2026
GET /trips?start_date=2026-03-01&end_date=2026-03-10
GET /trips?limit=25&offset=0
GET /trips?sort=trip_date&order=desc

---

### Get Single Trip

GET /trips/{trip_id}

---

### Update Trip

PUT /trips/{trip_id}

---

### Delete Trip

DELETE /trips/{trip_id}

---

# Income

### Add Income

POST /income

Body

* platform
* income_type
* amount
* date
* notes

---

### Get Income Records

GET /income

Query Parameters

Filtering

* day (YYYY-MM-DD)
* month (YYYY-MM)
* year (YYYY)
* start_date
* end_date
* platform

Pagination

* limit
* offset

Sorting

* sort
* order

Examples

GET /income?month=2026-03
GET /income?year=2026
GET /income?day=2026-03-12

---

### Update Income

PUT /income/{income_id}

---

### Delete Income

DELETE /income/{income_id}

---

# Expenses

### Add Expense

POST /expenses

Body

* category
* amount
* business_percentage
* date
* description
* receipt_id

---

### Get Expenses

GET /expenses

Query Parameters

Filtering

* day (YYYY-MM-DD)
* month (YYYY-MM)
* year (YYYY)
* start_date
* end_date
* category

Pagination

* limit
* offset

Sorting

* sort
* order

Examples

GET /expenses?month=2026-03
GET /expenses?year=2026

---

### Update Expense

PUT /expenses/{expense_id}

---

### Delete Expense

DELETE /expenses/{expense_id}

---

# Receipts

### Upload Receipt

POST /receipts

Content-Type

multipart/form-data

Body

* file (image)

Response

* receipt_id
* file_url

---

### Get Receipts

GET /receipts

Pagination supported.

---

### Delete Receipt

DELETE /receipts/{receipt_id}

---

# Dashboard

### Financial Summary

GET /dashboard

Query Parameters

* day (YYYY-MM-DD)
* month (YYYY-MM)
* year (YYYY)
* start_date
* end_date

Response Example

* total_miles
* total_income
* total_expenses
* estimated_deductions
* estimated_tax

---

# Reports

### Yearly Report

GET /reports/yearly

Query

* year

---

### Export Data

GET /reports/export

Query

* year
* format (csv or pdf)

---

# Subscriptions

### Get Subscription Status

GET /subscriptions

---

### Verify Apple Purchase

POST /subscriptions/verify

Used to validate Apple in-app purchase receipts.

---

# Health Check

### API Status

GET /health

Returns API health status.

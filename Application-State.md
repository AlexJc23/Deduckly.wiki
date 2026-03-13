# Deductly Application State

This document describes the client-side application state used by the Deductly mobile application.

The application state manages authentication, user data, trips, income, expenses, and subscription status. This state allows the mobile application to present real-time financial insights while communicating with the backend API.

---

# Core State Domains

The application is organized into several primary state domains.

* Authentication State
* User State
* Trip State
* Income State
* Expense State
* Receipt State
* Dashboard State
* Subscription State

Each domain represents a specific set of data used throughout the application.

---

# Authentication State

Manages user authentication and session information.

State Fields

* accessToken
* refreshToken
* isAuthenticated
* isLoading
* twoFactorRequired

Purpose

This state determines whether the user is logged in and allows authenticated API requests to be made.

---

# User State

Stores basic account information about the current user.

State Fields

* userId
* email
* state
* filingStatus
* createdAt

Purpose

Allows the application to personalize data and link financial records to the correct account.

---

# Trip State

Manages all trip-related information and mileage tracking.

State Fields

* trips (array of trip records)
* activeTrip
* isTracking
* tripStartTime
* tripStartLocation
* currentDistance

Purpose

Handles the lifecycle of a trip from start to finish while maintaining the trip history list.

---

# Income State

Tracks user-entered income records.

State Fields

* incomeRecords
* totalIncome
* filters

Purpose

Allows the application to display income summaries and historical earnings.

---

# Expense State

Manages deductible expenses recorded by the user.

State Fields

* expenses
* totalExpenses
* expenseFilters

Purpose

Allows the user to track business-related expenses and calculate deductions.

---

# Receipt State

Manages receipt images uploaded by the user.

State Fields

* receipts
* uploading
* scanResults

Purpose

Handles receipt uploads and stores parsed receipt data used to create expenses.

---

# Dashboard State

Aggregates financial information for display on the dashboard.

State Fields

* totalMiles
* totalIncome
* totalExpenses
* estimatedDeductions
* estimatedTaxes

Purpose

Provides a high-level financial overview to the user.

---

# Subscription State

Tracks whether the user has access to premium features.

State Fields

* isPremium
* productId
* expirationDate
* subscriptionStatus

Purpose

Controls access to premium functionality such as unlimited receipt scanning and advanced reports.

---

# Filtering State

Several features allow filtering by time period.

Supported Filters

* Day
* Month
* Year
* Custom Date Range

These filters affect:

* Trips
* Income
* Expenses
* Dashboard analytics

---

# Active Trip Flow

When a user begins tracking a trip, the application transitions into an active tracking state.

Trip Flow

1. User presses **Start Trip**
2. App records start location and start time
3. GPS updates calculate distance
4. User presses **End Trip**
5. Final trip data is sent to backend
6. Trip history state updates

---

# State Management Strategy

The application state will be managed using a centralized state system.

Possible implementations include:

* React Context
* Zustand
* Redux Toolkit

For the initial MVP, a lightweight state manager is recommended to keep complexity low.

---

# Data Synchronization

State data will be synchronized with the backend API.

General pattern

1. Fetch data from API
2. Store response in application state
3. Update UI
4. Persist changes through API requests

This ensures the mobile app remains synchronized with the backend database.

---

# Future State Considerations

Future versions of Deductly may introduce additional state domains such as:

* Background mileage detection
* Automated income imports
* AI categorization results
* Advanced analytics

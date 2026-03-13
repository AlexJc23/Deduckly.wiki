# Deductly Scope & Non-Goals

This document defines the scope of the Deductly MVP and outlines features that are intentionally **not included in the initial release**.

Defining non-goals helps maintain focus on the core value of the product and prevents unnecessary complexity during early development.

---

# Product Scope (MVP)

The initial version of Deductly focuses on helping gig economy workers track mileage, income, and expenses for tax deduction purposes.

The MVP includes the following core capabilities:

### Mileage Tracking

* Start and stop trip tracking
* GPS-based mileage calculation
* Trip history management
* Business vs personal trip categorization

---

### Income Tracking

* Manual entry of gig platform earnings
* Platform selection (DoorDash, Uber, etc.)
* Income history view
* Filtering by day, month, and year

---

### Expense Tracking

* Manual entry of expenses
* Expense categorization
* Receipt attachment
* Expense history and filtering

---

### Receipt Management

* Upload receipt images
* Associate receipts with expenses
* Store receipt files in cloud storage

---

### Financial Dashboard

* Total miles driven
* Total income
* Total expenses
* Estimated tax liability

---

### Subscription Model

* Free tier with limited features
* Premium tier unlocked through Apple In-App Purchases
* Monthly and annual subscription options

---

# Explicit Non-Goals (For MVP)

The following features are intentionally excluded from the first version of Deductly.

These may be considered in future releases but are not required for the MVP.

---

### Automatic Trip Detection

Deductly will **not automatically detect driving activity** in the initial release.

Users must manually start and stop trip tracking.

---

### Full Route Mapping

The application will **not store full GPS route paths** for each trip.

Only the following trip data will be stored:

* start location
* end location
* distance traveled

This simplifies storage requirements and reduces database load.

---

### Bank Account Integrations

Deductly will **not integrate with banking APIs** or financial institutions in the MVP.

All income and expenses will be manually entered by the user.

---

### Gig Platform Integrations

The application will **not automatically import earnings from gig platforms** such as:

* DoorDash
* Uber
* Instacart
* Spark

Income must be entered manually.

---

### Tax Filing

Deductly will **not file taxes or submit tax documents** on behalf of users.

The app provides estimates and records only.

Users are responsible for filing taxes through their preferred tax software or accountant.

---

### Web Application

The MVP will focus exclusively on the **mobile application**.

A web dashboard may be introduced in future versions.

---

### Multi-User Accounts

The MVP supports **single-user accounts only**.

Team or shared accounts are not included.

---

# Future Considerations

The following features may be explored in future versions:

* Automatic trip detection
* Gig platform income imports
* AI-based receipt categorization
* Advanced analytics and reporting
* Web dashboard access
* Accountant collaboration tools

---

# Guiding Principle

Deductly prioritizes simplicity and reliability.

The initial release focuses on solving one problem well:

**Helping gig workers track deductible driving expenses and income with minimal effort.**

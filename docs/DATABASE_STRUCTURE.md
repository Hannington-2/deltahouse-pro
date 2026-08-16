# RentFlow Pro — Database Structure Documentation

**Version:** 1.0  
**Database:** Supabase PostgreSQL  
**Status:** Initial Architecture  

---

# 1. Overview

RentFlow Pro uses **Supabase PostgreSQL** as its primary database.

The database is designed to support a rental property management system where:

- Landlords can manage multiple properties.
- Each property can contain multiple units.
- Tenants can occupy rental units.
- Caretakers can be assigned to properties.
- Landlords can manage tenants and leases.
- The system can generate invoices.
- Tenants can make payments.
- M-Pesa payments can be tracked and verified.
- Tenants can report maintenance issues.
- Users can receive notifications.
- Data access is controlled based on user roles.

---

# 2. Database Technology

## Primary Database

RentFlow Pro will use:

**Supabase PostgreSQL**

Supabase will provide:

- PostgreSQL database
- Authentication
- User management
- Row Level Security (RLS)
- Realtime capabilities
- File storage
- Database functions
- API access
- Edge Functions when needed

---

# 3. User Roles

RentFlow Pro will initially support four main roles:

```text
landlord
tenant
caretaker
admin
```

## Role Responsibilities

### Landlord

A landlord can:

- Create and manage properties.
- Create and manage units.
- Add tenants.
- Create leases.
- Create and manage invoices.
- View payments.
- View M-Pesa transactions.
- Assign caretakers to properties.
- View reports.
- Manage property-related information.

### Tenant

A tenant can:

- View their profile.
- View their active lease.
- View invoices.
- View payment history.
- Make payments.
- Receive M-Pesa payment requests.
- Submit maintenance requests.
- Receive notifications.

### Caretaker

A caretaker can:

- Access assigned properties.
- View units in assigned properties.
- View relevant tenant information.
- Receive maintenance assignments.
- Update maintenance requests.

### Admin

An administrator can manage the RentFlow platform according to future system requirements.

---

# 4. Main Database Architecture

The main database relationship is:

```text
auth.users
    │
    ▼
profiles
    │
    ├─────────────── properties
    │                     │
    │                     ▼
    │                   units
    │                     │
    │                     ▼
    │                   leases
    │                  /     \
    │                 ▼       ▼
    │              tenants  invoices
    │                         │
    │                         ▼
    │                      payments
    │                         │
    │                         ▼
    │                 mpesa_transactions
    │
    ├──────── caretaker_properties
    │
    ├──────── notifications
    │
    └──────── activity_logs
```

---

# 5. Authentication

Supabase Authentication manages user accounts.

The authentication table is:

```text
auth.users
```

This table is managed by Supabase.

RentFlow should **not directly modify** the `auth.users` table.

Application-specific user information will be stored in the `profiles` table.

---

# 6. Profiles Table

## Table Name

```text
profiles
```

The `profiles` table stores application-specific information about users.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Matches the Supabase authentication user ID |
| full_name | TEXT | User's full name |
| email | TEXT | User email address |
| phone | TEXT | User phone number |
| role | TEXT | landlord, tenant, caretaker, or admin |
| avatar_url | TEXT | Profile image URL |
| created_at | TIMESTAMPTZ | Account creation date |
| updated_at | TIMESTAMPTZ | Last update date |

## Relationship

```text
auth.users
     │
     ▼
 profiles
```

Each authenticated user should have one profile.

---

# 7. Properties Table

## Table Name

```text
properties
```

A landlord can own or manage multiple properties.

Examples include:

- Apartment buildings
- Residential estates
- Rental houses
- Commercial buildings
- Offices
- Mixed-use properties

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Property ID |
| landlord_id | UUID | Landlord who owns or manages the property |
| name | TEXT | Property name |
| property_type | TEXT | Property category |
| description | TEXT | Property description |
| address | TEXT | Physical address |
| city | TEXT | City |
| county | TEXT | County |
| country | TEXT | Country |
| total_units | INTEGER | Number of units |
| status | TEXT | active or inactive |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Relationship

```text
One Landlord
      │
      ▼
Many Properties
```

---

# 8. Units Table

## Table Name

```text
units
```

Each property can contain multiple rental units.

Example:

```text
Apartment Building
       │
       ├── A101
       ├── A102
       ├── A103
       └── A104
```

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Unit ID |
| property_id | UUID | Parent property |
| unit_number | TEXT | Unit identifier |
| unit_type | TEXT | Bedsitter, apartment, office, etc. |
| bedrooms | INTEGER | Number of bedrooms |
| bathrooms | INTEGER | Number of bathrooms |
| monthly_rent | NUMERIC(12,2) | Monthly rental amount |
| deposit_amount | NUMERIC(12,2) | Required deposit |
| status | TEXT | vacant, occupied, maintenance |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Relationship

```text
One Property
      │
      ▼
Many Units
```

---

# 9. Tenants Table

## Table Name

```text
tenants
```

The `tenants` table stores tenant-specific information.

A tenant may be added by a landlord before the tenant creates a RentFlow account.

Therefore, `user_id` should initially be allowed to be nullable.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Tenant ID |
| user_id | UUID | Optional link to user profile |
| full_name | TEXT | Tenant name |
| email | TEXT | Tenant email |
| phone | TEXT | Tenant phone number |
| national_id | TEXT | Optional identification number |
| emergency_contact | TEXT | Emergency contact name |
| emergency_phone | TEXT | Emergency contact phone |
| status | TEXT | active or inactive |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Important Rule

A tenant record can exist before the tenant has an account.

Later:

```text
Tenant Registers
      │
      ▼
Supabase Account Created
      │
      ▼
auth.users
      │
      ▼
profiles
      │
      ▼
Link user_id to tenants record
```

---

# 10. Leases Table

## Table Name

```text
leases
```

A lease connects:

```text
Tenant
   +
Unit
   +
Rental Agreement
```

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Lease ID |
| tenant_id | UUID | Tenant |
| unit_id | UUID | Rental unit |
| start_date | DATE | Lease start date |
| end_date | DATE | Lease end date |
| monthly_rent | NUMERIC(12,2) | Agreed monthly rent |
| deposit_amount | NUMERIC(12,2) | Deposit amount |
| payment_due_day | INTEGER | Day rent is due |
| status | TEXT | active, ended, terminated |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Relationship

```text
Tenant
   │
   ▼
 Lease
   │
   ▼
 Unit
   │
   ▼
Property
```

---

# 11. Caretaker Property Assignment Table

## Table Name

```text
caretaker_properties
```

A caretaker may manage multiple properties.

A property may also have multiple caretakers.

This creates a many-to-many relationship.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Assignment ID |
| caretaker_id | UUID | Caretaker user |
| property_id | UUID | Assigned property |
| assigned_by | UUID | Landlord or admin who assigned the caretaker |
| created_at | TIMESTAMPTZ | Assignment date |

## Relationship

```text
Caretaker
     │
     ▼
caretaker_properties
     │
     ▼
Properties
```

---

# 12. Invoices Table

## Table Name

```text
invoices
```

Invoices store financial charges.

Examples include:

- Monthly rent
- Water
- Electricity
- Garbage
- Parking
- Penalties
- Other charges

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Invoice ID |
| lease_id | UUID | Related lease |
| invoice_number | TEXT | Unique invoice number |
| invoice_type | TEXT | rent, utility, penalty, other |
| description | TEXT | Invoice description |
| amount | NUMERIC(12,2) | Total amount |
| amount_paid | NUMERIC(12,2) | Amount already paid |
| balance | NUMERIC(12,2) | Remaining balance |
| due_date | DATE | Payment deadline |
| status | TEXT | unpaid, partial, paid, overdue |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Example

```text
Invoice Number: INV-2026-00125

Monthly Rent: KES 25,000
Amount Paid: KES 10,000
Balance: KES 15,000
Status: Partial
```

---

# 13. Payments Table

## Table Name

```text
payments
```

Every confirmed payment should be stored in this table.

An invoice may receive multiple payments.

This supports installment payments.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Payment ID |
| invoice_id | UUID | Related invoice |
| tenant_id | UUID | Tenant making payment |
| amount | NUMERIC(12,2) | Payment amount |
| payment_method | TEXT | mpesa, bank, cash, card |
| transaction_reference | TEXT | External transaction reference |
| payment_date | TIMESTAMPTZ | Payment date |
| status | TEXT | pending, completed, failed, reversed |
| created_at | TIMESTAMPTZ | Record creation date |

## Relationship

```text
Invoice
   │
   ▼
Payments
```

---

# 14. M-Pesa Transactions Table

## Table Name

```text
mpesa_transactions
```

This table stores M-Pesa-specific transaction information.

M-Pesa information should be stored separately from the general `payments` table.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Transaction record ID |
| payment_id | UUID | Linked RentFlow payment |
| merchant_request_id | TEXT | M-Pesa merchant request ID |
| checkout_request_id | TEXT | STK Push request ID |
| mpesa_receipt_number | TEXT | M-Pesa receipt number |
| phone_number | TEXT | Paying phone number |
| amount | NUMERIC(12,2) | Payment amount |
| transaction_date | TIMESTAMPTZ | M-Pesa transaction date |
| result_code | TEXT | Daraja result code |
| result_description | TEXT | Daraja result message |
| raw_callback | JSONB | Original callback data |
| status | TEXT | pending, completed, failed |
| created_at | TIMESTAMPTZ | Record creation date |

## M-Pesa Payment Flow

```text
Tenant
   │
   ▼
RentFlow
   │
   ▼
Create Pending Payment
   │
   ▼
Initiate STK Push
   │
   ▼
Store checkout_request_id
   │
   ▼
Tenant Enters M-Pesa PIN
   │
   ▼
Daraja Callback
   │
   ▼
Verify Transaction
   │
   ▼
Update mpesa_transactions
   │
   ▼
Update payments
   │
   ▼
Update Invoice Balance
```

---

# 15. Maintenance Requests Table

## Table Name

```text
maintenance_requests
```

Tenants can report problems requiring maintenance.

Examples:

- Water leak
- Electrical issue
- Plumbing problem
- Broken door
- Security problem

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Request ID |
| property_id | UUID | Property |
| unit_id | UUID | Unit |
| tenant_id | UUID | Reporting tenant |
| assigned_to | UUID | Assigned caretaker |
| title | TEXT | Issue title |
| description | TEXT | Detailed description |
| priority | TEXT | low, medium, high, urgent |
| status | TEXT | open, assigned, in_progress, resolved |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update date |

---

# 16. Maintenance Updates Table

## Table Name

```text
maintenance_updates
```

A maintenance request may have multiple updates.

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Update ID |
| request_id | UUID | Maintenance request |
| user_id | UUID | User creating the update |
| message | TEXT | Update message |
| created_at | TIMESTAMPTZ | Date created |

## Relationship

```text
Maintenance Request
         │
         ▼
Multiple Maintenance Updates
```

---

# 17. Notifications Table

## Table Name

```text
notifications
```

This table stores in-app notifications.

Examples:

- Payment received
- Invoice generated
- Payment overdue
- Maintenance request assigned
- Lease ending soon

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Notification ID |
| user_id | UUID | Notification recipient |
| title | TEXT | Notification title |
| message | TEXT | Notification message |
| type | TEXT | payment, invoice, maintenance, system |
| is_read | BOOLEAN | Read status |
| created_at | TIMESTAMPTZ | Creation date |

---

# 18. Documents Table

## Table Name

```text
documents
```

The actual files should be stored in:

```text
Supabase Storage
```

The PostgreSQL database should only store information about the files.

Examples:

- Lease agreements
- Tenant documents
- Identification documents
- Property documents
- Payment receipts

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Document ID |
| uploaded_by | UUID | User who uploaded |
| tenant_id | UUID | Optional tenant |
| property_id | UUID | Optional property |
| lease_id | UUID | Optional lease |
| document_type | TEXT | lease, id, receipt, property |
| file_name | TEXT | File name |
| file_path | TEXT | Supabase Storage path |
| created_at | TIMESTAMPTZ | Upload date |

---

# 19. Activity Logs Table

## Table Name

```text
activity_logs
```

This table is recommended for accountability and auditing.

Examples:

```text
Landlord created property
Landlord added tenant
Tenant made payment
Caretaker updated maintenance request
Admin updated user
```

## Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Log ID |
| user_id | UUID | User performing action |
| action | TEXT | Action performed |
| entity_type | TEXT | Affected table or entity |
| entity_id | UUID | Affected record |
| details | JSONB | Additional information |
| created_at | TIMESTAMPTZ | Action date |

---

# 20. Core Database Tables

The core RentFlow database consists of:

```text
profiles
properties
units
tenants
leases
invoices
payments
mpesa_transactions
caretaker_properties
maintenance_requests
notifications
```

---

# 21. Additional Operational Tables

These should be added after the core system is stable:

```text
maintenance_updates
documents
activity_logs
```

---

# 22. Complete Table Summary

## User Management

```text
auth.users
profiles
```

## Property Management

```text
properties
units
caretaker_properties
```

## Tenant Management

```text
tenants
leases
```

## Financial Management

```text
invoices
payments
mpesa_transactions
```

## Operations

```text
maintenance_requests
maintenance_updates
documents
```

## System

```text
notifications
activity_logs
```

---

# 23. Complete Relationship Diagram

```text
auth.users
    │
    ▼
profiles
    │
    ├──────────────────────────────┐
    │                              │
    ▼                              ▼
properties                 caretaker_properties
    │                              │
    ▼                              ▼
units                        caretakers
    │
    ▼
leases
    │
    ├───────────────┐
    │               │
    ▼               ▼
tenants          invoices
                    │
                    ▼
                 payments
                    │
                    ▼
            mpesa_transactions


properties
    │
    ▼
maintenance_requests
    │
    ▼
maintenance_updates
```

---

# 24. Security and Row Level Security

RentFlow must use Supabase Row Level Security (RLS).

## Landlord Access

A landlord should only access:

- Their own profile.
- Their own properties.
- Units belonging to their properties.
- Tenants associated with their properties.
- Leases associated with their units.
- Invoices associated with their properties.
- Payments associated with their invoices.
- Caretakers assigned to their properties.

## Tenant Access

A tenant should only access:

- Their own profile.
- Their tenant record.
- Their active lease.
- Their invoices.
- Their payments.
- Their own maintenance requests.
- Their own documents.

A tenant must never access another tenant's private information.

## Caretaker Access

A caretaker should only access:

- Properties assigned to them.
- Units in assigned properties.
- Relevant tenant information.
- Maintenance requests assigned to them.

Caretakers should not access sensitive financial data unless explicitly required.

## Admin Access

Administrators may access the full system depending on the final RentFlow platform requirements.

---

# 25. Important Database Rules

## IDs

All major tables should use:

```text
UUID
```

## Financial Amounts

All money values should use:

```text
NUMERIC(12,2)
```

Do not use floating-point numbers for financial amounts.

Do not use:

```text
FLOAT
```

for rent, invoices, or payments.

## Dates and Time

Use:

```text
TIMESTAMPTZ
```

for timestamps.

Use:

```text
DATE
```

for dates such as lease start and end dates.

## Structured External Data

Use:

```text
JSONB
```

for structured data such as:

- M-Pesa callbacks
- Audit details
- Additional transaction metadata

## Important Financial Records

Avoid permanently deleting:

- Payments
- M-Pesa transactions
- Important invoices

Use statuses where appropriate:

```text
active
inactive
archived
cancelled
pending
completed
failed
reversed
```

---

# 26. Recommended Database Indexes

Indexes should be created on frequently searched fields and foreign keys.

Recommended indexes:

```text
properties.landlord_id

units.property_id

tenants.user_id

leases.tenant_id
leases.unit_id
leases.status

invoices.lease_id
invoices.status
invoices.due_date

payments.invoice_id
payments.tenant_id
payments.transaction_reference
payments.status

mpesa_transactions.checkout_request_id
mpesa_transactions.mpesa_receipt_number
mpesa_transactions.status

maintenance_requests.property_id
maintenance_requests.unit_id
maintenance_requests.tenant_id
maintenance_requests.assigned_to
maintenance_requests.status

notifications.user_id
notifications.is_read
```

---

# 27. Database Build Order

The database should be built in the following order.

## Phase 1 — Authentication

```text
auth.users
profiles
```

## Phase 2 — Property Management

```text
properties
units
caretaker_properties
```

## Phase 3 — Tenant Management

```text
tenants
leases
```

## Phase 4 — Financial Management

```text
invoices
payments
mpesa_transactions
```

## Phase 5 — Operations

```text
maintenance_requests
maintenance_updates
documents
notifications
activity_logs
```

---

# 28. Minimum Viable Product Database

The first working version of RentFlow should begin with these tables:

```text
profiles
properties
units
tenants
leases
invoices
payments
mpesa_transactions
caretaker_properties
maintenance_requests
notifications
```

These tables provide the foundation for:

- Property management.
- Unit management.
- Tenant management.
- Lease management.
- Invoice management.
- Payment tracking.
- M-Pesa integration.
- Caretaker management.
- Maintenance management.
- Notifications.

---

# 29. Future Database Tables

These tables can be added later as RentFlow grows:

```text
expenses
vendors
property_expenses
utility_meters
meter_readings
announcements
messages
support_tickets
subscription_plans
subscriptions
audit_reports
```

These features should not delay development of the core system.

---

# 30. Frontend Database Connection Architecture

React components should not contain database queries everywhere.

RentFlow should follow this structure:

```text
React Pages and Components
          │
          ▼
      Custom Hooks
          │
          ▼
       Services
          │
          ▼
   Supabase Client
          │
          ▼
 Supabase PostgreSQL
```

Example:

```text
Properties.jsx
       │
       ▼
useProperties.js
       │
       ▼
propertyService.js
       │
       ▼
supabase.js
       │
       ▼
properties table
```

This keeps the code organized and easier to maintain.

---

# 31. Supabase Client Location

The Supabase client will be stored at:

```text
src/lib/supabase.js
```

The service files will use this client.

Example service structure:

```text
src/services/
├── authService.js
├── propertyService.js
├── tenantService.js
├── paymentService.js
├── invoiceService.js
└── mpesaService.js
```

---

# 32. Environment Variables

The React frontend will use:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

These values are used by:

```text
src/lib/supabase.js
```

## Security Warning

Never place the Supabase service role key inside the React frontend.

The service role key must only be used in a secure environment such as:

- A secure backend server.
- A Supabase Edge Function.
- Another protected server-side environment.

---

# 33. Final Database Principle

RentFlow follows this main business flow:

```text
USER
  │
  ▼
PROFILE
  │
  ▼
ROLE
  │
  ▼
PROPERTY ACCESS
  │
  ▼
PROPERTY
  │
  ▼
UNIT
  │
  ▼
LEASE
  │
  ▼
INVOICE
  │
  ▼
PAYMENT
  │
  ▼
M-PESA TRANSACTION
```

This architecture is designed to provide RentFlow Pro with a secure and scalable foundation for managing rental properties, tenants, leases, invoices, payments, M-Pesa transactions, caretakers, and maintenance operations.

---

# 34. Development Recommendation

The recommended development order is:

1. Set up Supabase project.
2. Configure Supabase Authentication.
3. Create the `profiles` table.
4. Implement user roles.
5. Create `properties`.
6. Create `units`.
7. Create `tenants`.
8. Create `leases`.
9. Create `invoices`.
10. Create `payments`.
11. Create `mpesa_transactions`.
12. Create caretaker assignments.
13. Create maintenance requests.
14. Add notifications.
15. Implement Row Level Security policies.
16. Connect the React application.
17. Test each role separately.
18. Implement secure M-Pesa processing.

---

# End of Documentation
# RentFlow Pro — Authentication Documentation

**Version:** 1.0  
**Authentication Provider:** Supabase Auth  
**Database:** Supabase PostgreSQL  
**Status:** Initial Architecture  

---

# 1. Overview

RentFlow Pro uses **Supabase Authentication** to manage user accounts and secure access to the application.

The authentication system is responsible for:

- User registration.
- User login.
- User logout.
- Session management.
- Password security.
- Password reset.
- Email verification.
- User identity management.
- Role-based access.
- Protected routes.
- Secure access to RentFlow data.

RentFlow will support multiple user roles:

```text
landlord
tenant
caretaker
admin
```

Authentication determines **who the user is**.

Authorization determines **what the user is allowed to access**.

These two concepts must remain separate.

---

# 2. Authentication Architecture

The complete authentication flow is:

```text
USER
  │
  ▼
REGISTER / LOGIN
  │
  ▼
SUPABASE AUTH
  │
  ▼
auth.users
  │
  ▼
AUTHENTICATED USER
  │
  ▼
profiles
  │
  ▼
USER ROLE
  │
  ▼
ROLE-BASED ACCESS
  │
  ▼
PROTECTED RENTFLOW PAGES
```

---

# 3. Authentication Technology

RentFlow Pro will use:

```text
Supabase Auth
```

Supabase Auth handles:

- Email and password authentication.
- Password hashing.
- Login sessions.
- JWT tokens.
- Session refresh.
- Password recovery.
- Email confirmation.
- User identity management.

The frontend should never manually handle password hashing.

Passwords are managed securely by Supabase Authentication.

---

# 4. Main Authentication Components

The authentication system will have the following major parts:

```text
Supabase Auth
        │
        ├── Registration
        ├── Login
        ├── Logout
        ├── Session Management
        ├── Password Reset
        └── Email Verification

React Application
        │
        ├── AuthContext
        ├── ProtectedRoute
        ├── RoleRoute
        ├── Auth Hooks
        └── Auth Services

Supabase Database
        │
        ├── auth.users
        └── profiles
```

---

# 5. Supabase Authentication Table

Supabase manages the following table:

```text
auth.users
```

This table contains authentication information such as:

- User ID.
- Email.
- Authentication provider.
- Encrypted password information.
- Account creation date.
- Authentication metadata.

## Important Rule

Do not directly edit:

```text
auth.users
```

RentFlow application-specific information should be stored in:

```text
profiles
```

---

# 6. Profiles Table

Every authenticated RentFlow user should have a profile.

## Table

```text
profiles
```

## Recommended Fields

| Field | Type | Description |
|---|---|---|
| id | UUID | Matches `auth.users.id` |
| full_name | TEXT | User's full name |
| email | TEXT | User email |
| phone | TEXT | User phone number |
| role | TEXT | User role |
| avatar_url | TEXT | Profile image |
| created_at | TIMESTAMPTZ | Creation date |
| updated_at | TIMESTAMPTZ | Last update |

## Relationship

```text
auth.users
     │
     │ 1:1
     ▼
profiles
```

Each user should have one profile.

---

# 7. User Roles

RentFlow Pro initially supports:

```text
landlord
tenant
caretaker
admin
```

## Landlord

Landlords can access:

```text
Dashboard
Properties
Units
Tenants
Leases
Invoices
Payments
Reports
Settings
```

## Tenant

Tenants can access:

```text
Dashboard
My Lease
My Unit
Invoices
Payments
Maintenance
Notifications
Profile
```

## Caretaker

Caretakers can access:

```text
Dashboard
Assigned Properties
Units
Maintenance Requests
Notifications
Profile
```

## Admin

Admins may access:

```text
System Dashboard
Users
Properties
Platform Management
Subscriptions
System Reports
Settings
```

---

# 8. Registration Flow

The basic registration process is:

```text
USER
  │
  ▼
REGISTER PAGE
  │
  ▼
ENTER DETAILS
  │
  ├── Full Name
  ├── Email
  ├── Phone
  ├── Password
  └── Confirm Password
  │
  ▼
VALIDATE FORM
  │
  ▼
SUPABASE SIGN UP
  │
  ▼
auth.users CREATED
  │
  ▼
profiles CREATED
  │
  ▼
EMAIL VERIFICATION
  │
  ▼
ACCOUNT ACTIVATED
```

---

# 9. Landlord Registration

Landlords can create their own accounts.

Registration information:

```text
Full Name
Email
Phone Number
Password
Confirm Password
```

Initial role:

```text
landlord
```

After successful registration:

```text
auth.users
     │
     ▼
profiles
     │
role = landlord
     │
     ▼
Landlord Dashboard
```

---

# 10. Tenant Account Flow

Tenants may be added to RentFlow before they have an account.

Example:

```text
Landlord
   │
   ▼
Adds Tenant
   │
   ├── Name
   ├── Phone
   └── Email
   │
   ▼
Tenant Record Created
```

The tenant may later create a RentFlow account.

After registration:

```text
Tenant Registers
      │
      ▼
auth.users Created
      │
      ▼
profiles Created
      │
role = tenant
      │
      ▼
Link Account to Existing Tenant Record
```

This avoids duplicate tenant information.

---

# 11. Caretaker Account Flow

Caretakers should normally be created or invited by a landlord.

Recommended flow:

```text
Landlord
   │
   ▼
Creates / Invites Caretaker
   │
   ▼
Caretaker Receives Invitation
   │
   ▼
Creates Password
   │
   ▼
Account Activated
   │
   ▼
Caretaker Assigned to Property
```

The caretaker role is:

```text
caretaker
```

Property access is controlled using:

```text
caretaker_properties
```

---

# 12. Login Flow

The login process is:

```text
USER
  │
  ▼
LOGIN PAGE
  │
  ├── Email
  └── Password
  │
  ▼
FORM VALIDATION
  │
  ▼
SUPABASE SIGN IN
  │
  ▼
AUTHENTICATION SUCCESS
  │
  ▼
LOAD USER PROFILE
  │
  ▼
CHECK ROLE
  │
  ▼
REDIRECT TO CORRECT DASHBOARD
```

Example:

```text
landlord
    ▼
/landlord/dashboard


tenant
    ▼
/tenant/dashboard


caretaker
    ▼
/caretaker/dashboard


admin
    ▼
/admin/dashboard
```

---

# 13. Login Page

Suggested route:

```text
/login
```

The login page should contain:

- RentFlow logo.
- Welcome message.
- Email input.
- Password input.
- Show/hide password button.
- Remember session if required.
- Login button.
- Forgot password link.
- Registration link.
- Error messages.
- Loading state.

---

# 14. Registration Page

Suggested route:

```text
/register
```

The page should contain:

- Full name.
- Email.
- Phone number.
- Password.
- Confirm password.
- Terms acceptance.
- Create account button.
- Login link.
- Form validation.
- Error messages.
- Loading state.

---

# 15. Password Requirements

Passwords should have minimum security requirements.

Recommended requirements:

```text
Minimum 8 characters
At least one uppercase letter
At least one lowercase letter
At least one number
At least one special character
```

Example:

```text
RentFlow@2026
```

The application should show password strength feedback.

---

# 16. Forgot Password Flow

Suggested route:

```text
/forgot-password
```

Flow:

```text
USER
  │
  ▼
FORGOT PASSWORD
  │
  ▼
ENTER EMAIL
  │
  ▼
SUBMIT REQUEST
  │
  ▼
SUPABASE SENDS RESET EMAIL
  │
  ▼
USER CLICKS RESET LINK
  │
  ▼
RESET PASSWORD PAGE
  │
  ▼
ENTER NEW PASSWORD
  │
  ▼
PASSWORD UPDATED
  │
  ▼
LOGIN
```

---

# 17. Reset Password Page

Suggested route:

```text
/reset-password
```

Fields:

```text
New Password
Confirm New Password
```

The system should:

1. Validate the session from the reset link.
2. Validate password requirements.
3. Confirm passwords match.
4. Update the password through Supabase.
5. Redirect the user after success.

---

# 18. Logout Flow

When a user logs out:

```text
USER CLICKS LOGOUT
       │
       ▼
SUPABASE SIGN OUT
       │
       ▼
SESSION REMOVED
       │
       ▼
AUTH STATE CLEARED
       │
       ▼
REDIRECT TO /login
```

The user should no longer access protected pages.

---

# 19. Session Management

Supabase manages authenticated sessions.

RentFlow should:

- Detect whether a user is logged in.
- Load the active user session.
- Listen for authentication changes.
- Restore valid sessions after page refresh.
- Redirect unauthenticated users.
- Clear application authentication state after logout.

Authentication state should be available globally.

---

# 20. Auth Context

The application should use:

```text
AuthContext
```

Recommended location:

```text
src/context/AuthContext.jsx
```

The context should provide:

```text
user
profile
role
session
loading
signUp
signIn
signOut
resetPassword
updatePassword
```

Application flow:

```text
App
 │
 ▼
AuthProvider
 │
 ├── Navbar
 ├── Routes
 ├── Protected Pages
 └── Components
```

---

# 21. Authentication Hook

Recommended custom hook:

```text
useAuth.js
```

Location:

```text
src/hooks/useAuth.js
```

Example usage:

```text
const {
  user,
  profile,
  role,
  loading,
  signIn,
  signOut
} = useAuth();
```

This prevents components from directly managing authentication logic.

---

# 22. Authentication Service

Recommended location:

```text
src/services/authService.js
```

The authentication service should contain functions for:

```text
signUp()
signIn()
signOut()
getCurrentUser()
getSession()
resetPassword()
updatePassword()
getProfile()
updateProfile()
```

The React pages and components should communicate through the service and context rather than placing Supabase authentication code everywhere.

---

# 23. Protected Routes

Protected routes prevent unauthenticated users from accessing private pages.

Recommended component:

```text
ProtectedRoute.jsx
```

Location:

```text
src/components/auth/ProtectedRoute.jsx
```

Logic:

```text
User Logged In?
       │
       ├── NO
       │     │
       │     ▼
       │   /login
       │
       └── YES
             │
             ▼
       Allow Access
```

Protected routes should include:

```text
/dashboard
/properties
/units
/tenants
/leases
/invoices
/payments
/maintenance
/settings
```

---

# 24. Role-Based Routes

Some routes must only be accessed by specific roles.

Recommended component:

```text
RoleRoute.jsx
```

Location:

```text
src/components/auth/RoleRoute.jsx
```

Example:

```text
Landlord Route
Allowed Roles:
landlord
admin
```

```text
Tenant Route
Allowed Roles:
tenant
```

```text
Caretaker Route
Allowed Roles:
caretaker
admin
```

Flow:

```text
USER REQUESTS PAGE
        │
        ▼
AUTHENTICATED?
        │
   ┌────┴────┐
   │         │
  NO        YES
   │         │
   ▼         ▼
LOGIN    CHECK ROLE
             │
             ▼
       ROLE ALLOWED?
             │
        ┌────┴────┐
        │         │
       NO        YES
        │         │
        ▼         ▼
     UNAUTHORIZED ACCESS PAGE
```

---

# 25. Unauthorized Page

Suggested route:

```text
/unauthorized
```

The page should display:

```text
Access Denied

You do not have permission to access this page.
```

It should provide:

```text
Go to Dashboard
Go Back
Logout
```

---

# 26. Authentication Folder Structure

The authentication files should be organized as follows:

```text
src/
│
├── components/
│   └── auth/
│       ├── ProtectedRoute.jsx
│       ├── ProtectedRoute.css
│       ├── RoleRoute.jsx
│       └── RoleRoute.css
│
├── context/
│   └── AuthContext.jsx
│
├── hooks/
│   └── useAuth.js
│
├── lib/
│   └── supabase.js
│
├── pages/
│   └── auth/
│       ├── Login.jsx
│       ├── Login.css
│       ├── Register.jsx
│       ├── Register.css
│       ├── ForgotPassword.jsx
│       ├── ForgotPassword.css
│       ├── ResetPassword.jsx
│       ├── ResetPassword.css
│       └── Unauthorized.jsx
│
├── services/
│   └── authService.js
│
└── utils/
    └── authHelpers.js
```

---

# 27. Authentication Page Routes

Recommended routes:

| Route | Page | Access |
|---|---|---|
| `/login` | Login | Public |
| `/register` | Registration | Public |
| `/forgot-password` | Forgot Password | Public |
| `/reset-password` | Reset Password | Public with valid reset session |
| `/unauthorized` | Access Denied | Authenticated |
| `/profile` | User Profile | Protected |

---

# 28. Dashboard Routes

Recommended dashboard routes:

## Landlord

```text
/landlord/dashboard
/landlord/properties
/landlord/units
/landlord/tenants
/landlord/leases
/landlord/invoices
/landlord/payments
/landlord/maintenance
/landlord/reports
/landlord/settings
```

## Tenant

```text
/tenant/dashboard
/tenant/lease
/tenant/unit
/tenant/invoices
/tenant/payments
/tenant/maintenance
/tenant/notifications
/tenant/profile
```

## Caretaker

```text
/caretaker/dashboard
/caretaker/properties
/caretaker/units
/caretaker/maintenance
/caretaker/notifications
/caretaker/profile
```

## Admin

```text
/admin/dashboard
/admin/users
/admin/properties
/admin/reports
/admin/settings
```

---

# 29. Authentication Error Handling

The application should handle errors clearly.

Examples:

```text
Invalid email or password.
```

```text
An account with this email already exists.
```

```text
Please verify your email before logging in.
```

```text
Your session has expired. Please log in again.
```

```text
You do not have permission to access this page.
```

```text
Unable to connect. Please check your internet connection.
```

Do not expose technical database errors directly to users.

---

# 30. Loading States

Authentication actions must show loading states.

Examples:

```text
Logging in...
Creating your account...
Sending reset email...
Resetting password...
Loading your account...
```

Buttons should be disabled while authentication requests are processing.

This prevents duplicate requests.

---

# 31. Authentication Security Rules

RentFlow must follow these security rules.

## Never Store Passwords

Never store passwords in:

```text
profiles
localStorage
sessionStorage
React state
custom database tables
```

Passwords are handled by Supabase Auth.

---

## Never Expose the Service Role Key

The following must never be included in the React frontend:

```text
SUPABASE_SERVICE_ROLE_KEY
```

Only use:

```text
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

in the frontend.

---

## Use Row Level Security

Authentication alone is not enough.

Supabase RLS must ensure users can only access data they are allowed to see.

Example:

```text
Tenant A
   │
   └── Can only access Tenant A data
```

Tenant A must not be able to modify an API request and access Tenant B data.

Security must be enforced at the database level.

---

# 32. Authentication and Authorization

The system separates authentication from authorization.

## Authentication

Question:

```text
Who is this user?
```

Example:

```text
User ID: abc-123
Email: user@example.com
```

## Authorization

Question:

```text
What is this user allowed to do?
```

Example:

```text
Role: landlord

Allowed:
- Manage properties
- Manage units
- Manage tenants
```

The flow is:

```text
IDENTITY
   │
   ▼
AUTHENTICATION
   │
   ▼
PROFILE
   │
   ▼
ROLE
   │
   ▼
AUTHORIZATION
   │
   ▼
DATABASE RLS
```

---

# 33. Complete Authentication Flow

The complete application authentication flow is:

```text
USER OPENS RENTFLOW
        │
        ▼
CHECK SUPABASE SESSION
        │
   ┌────┴────┐
   │         │
 NO SESSION  SESSION EXISTS
   │         │
   ▼         ▼
PUBLIC     LOAD USER
PAGES         │
   │          ▼
   ▼      LOAD PROFILE
LOGIN          │
               ▼
           CHECK ROLE
               │
               ▼
        LOAD CORRECT DASHBOARD
```

---

# 34. Development Build Order

Authentication should be built in this order:

## Step 1

Create the Supabase project.

## Step 2

Configure environment variables:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

## Step 3

Create:

```text
src/lib/supabase.js
```

## Step 4

Configure Supabase Authentication.

## Step 5

Create the `profiles` table.

## Step 6

Create the authentication service:

```text
src/services/authService.js
```

## Step 7

Create:

```text
AuthContext.jsx
```

## Step 8

Create:

```text
useAuth.js
```

## Step 9

Create the Login page.

## Step 10

Create the Registration page.

## Step 11

Create the Forgot Password page.

## Step 12

Create the Reset Password page.

## Step 13

Create:

```text
ProtectedRoute.jsx
```

## Step 14

Create:

```text
RoleRoute.jsx
```

## Step 15

Connect role-based dashboards.

## Step 16

Implement Supabase Row Level Security.

## Step 17

Test every role separately.

---

# 35. Authentication Testing Checklist

Before considering authentication complete, test:

## Registration

- [ ] User can register.
- [ ] Duplicate emails are rejected.
- [ ] Password validation works.
- [ ] Profile is created.
- [ ] Correct role is assigned.
- [ ] Email verification works if enabled.

## Login

- [ ] Correct credentials log in.
- [ ] Incorrect credentials are rejected.
- [ ] Session is created.
- [ ] Correct dashboard loads.

## Logout

- [ ] Session is removed.
- [ ] Protected pages become inaccessible.
- [ ] User is redirected correctly.

## Password Reset

- [ ] Reset email is sent.
- [ ] Reset link works.
- [ ] New password can be saved.
- [ ] User can log in with the new password.

## Protected Routes

- [ ] Logged-out users cannot access protected pages.
- [ ] Users are redirected to login.

## Roles

- [ ] Landlord cannot access admin-only pages.
- [ ] Tenant cannot access landlord pages.
- [ ] Caretaker cannot access unauthorized properties.
- [ ] Admin permissions work correctly.

## Security

- [ ] RLS is enabled.
- [ ] Users cannot access another user's data.
- [ ] Service role key is not exposed.
- [ ] Passwords are never stored manually.

---

# 36. Final Authentication Architecture

The final RentFlow authentication structure is:

```text
                 RENTFLOW USER
                       │
                       ▼
               SUPABASE AUTH
                       │
                       ▼
                  auth.users
                       │
                       ▼
                   profiles
                       │
                       ▼
                ROLE ASSIGNMENT
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
    LANDLORD        TENANT        CARETAKER
        │              │              │
        ▼              ▼              ▼
   LANDLORD        TENANT        CARETAKER
   DASHBOARD       DASHBOARD     DASHBOARD
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
             SUPABASE ROW LEVEL
                  SECURITY
                       │
                       ▼
                AUTHORIZED DATA
```

---

# 37. Final Principle

RentFlow authentication follows this rule:

```text
SUPABASE AUTH
      │
      ▼
IDENTIFY USER
      │
      ▼
LOAD PROFILE
      │
      ▼
CHECK ROLE
      │
      ▼
PROTECT ROUTES
      │
      ▼
ENFORCE DATABASE SECURITY
      │
      ▼
ALLOW ONLY AUTHORIZED ACTIONS
```

Authentication should always work together with:

```text
Supabase Authentication
+
Profiles
+
User Roles
+
Protected Routes
+
Role-Based Routes
+
Row Level Security
```

This provides RentFlow Pro with a secure and scalable authentication foundation.

---

# End of Authentication Documentation
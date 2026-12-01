# Residential Community Management System — Functional Specification

## 1. Overview
The **Residential Community Management System** is a multi-tenant platform for managing condominiums, gated neighborhoods, apartment towers, and residential complexes. It centralizes administration, resident self-service, financial tracking, amenity reservations, and visitor access control.

All entity, role, status, and field names defined in this specification are the canonical English identifiers to be used across source code, API contracts, and PostgreSQL database schemas.

---

## 2. System Architecture
* **Backend:** REST API built with **.NET 10** and **PostgreSQL** (EF Core), secured with **Bearer token authentication**.
* **Web Frontend:** Single-page application built with **Angular**.
* **Mobile Application:** Cross-platform mobile app built with **Flutter** *(planned for a later phase; API contracts must remain mobile-ready)*.
* **Hosting:** Deployed to **Azure** services.

---

## 3. Core Domain Entities

| Entity | Description & Key Rules |
| :--- | :--- |
| **`User`** | Any authenticated account in the system, ranging from `Super Admin` to `Resident`. |
| **`Community`** | A condominium, gated residential complex, apartment tower, or housing development. |
| **`Property`** | An individual house, apartment, or unit belonging to a `Community`. |
| **`Amenity`** | A shared common-use space (e.g., event terrace, pool, gym). May require reservations and optionally define restricted days or operating hours. |
| **`Fee`** | Monthly maintenance fees billed to residents. |
| **`Bylaws`** | Documents defining the internal rules and regulations for a `Community`. |
| **`Support Ticket`** | Incident or maintenance reports submitted by residents. May optionally include an attached photo. Tracks a status lifecycle: `Open` *(default)*, `In Progress`, `Resolved`, or `Closed`. |
| **`Payment`** | Payment records submitted by residents for maintenance fees, fines, or additional services (e.g., amenity reservations). Tracks a validation status: `Pending Validation` or `Validated` (confirmed by administrative staff). |
| **`Announcement`** | Notices published by administrative staff and displayed on the `Dashboard` for residents upon sign-in. |
| **`Visitor`** | Pre-registered visitor or service provider access records requested by residents, paired with a scannable QR code. |

---

## 4. Users, Attributes, and Roles

### 4.1 Common `User` Attributes
Every `User` record must include the following attributes:

| Field | Type / Constraint | Notes |
| :--- | :--- | :--- |
| `email` | String (required, unique) | Primary login and invitation identifier. |
| `fullname` | String (required) | Full display name. |
| `role` | Enum (required) | One of `Resident`, `Community Staff`, `Community Admin`, or `Super Admin`. |
| `phone` | String (required) | Contact phone number. |
| `photo` | String / URL (optional) | Profile image. |
| `Tier` | Enum (conditional) | Required **only** for `Community Admin` accounts (`Free`, `Plus`, `Pro`). |
| `Is Owner` | Boolean | `true` if the user owns the property; `false` if the user is a tenant only. |

### 4.2 Role Definitions
* **`Resident`**: Base-level user who lives in and/or owns at least one `Property` in one or more communities. Must have an associated username, `email`, and `phone`.
* **`Community Staff`**: Administrative assistant with scoped access to one or more assigned communities. Can perform delegated operational tasks (such as validating payments or tracking support tickets) based on granular permissions granted by a `Community Admin`.
* **`Community Admin`**: General administrator for one or more communities (governed by their subscription `Tier`). Can perform all `Community Staff` tasks, manage `Resident` accounts, and—on the `Pro` tier—create `Community Staff` accounts with granular task permissions.
* **`Super Admin`**: System-wide administrator with full control over all platform functions, user accounts, and communities.

---

## 5. Authentication, Registration, and Onboarding

### 5.1 Authentication Rules
* All API endpoints require **Bearer token authentication** (except public sign-in, OAuth callback, subscription sign-up, and invitation acceptance endpoints).
* All user roles may link their account to an **OAuth** provider (**Google**, **Facebook**, or **Microsoft**), either at registration time or later from their account settings.
* All users must have a password configured **unless** their account was created via an OAuth provider.

### 5.2 Role-Based Registration Flows
1. **`Super Admin`:**
   * A single initial `Super Admin` account is provisioned via a database migration.
   * Only an existing `Super Admin` can create additional `Super Admin` accounts (as well as accounts of any other role).
2. **`Community Admin`:**
   * Self-registers via a public subscription sign-up page by providing user details and selecting a subscription `Tier`.
   * Can create `Resident` accounts directly or send email invitation links for their assigned communities.
   * Can create `Community Staff` accounts **only if** subscribed to the `Pro` tier, and can assign granular task-level permissions to each staff member (e.g., approve payments, manage support tickets, create/invite residents).
3. **`Community Staff`:**
   * Created by a `Pro`-tier `Community Admin` (or `Super Admin`).
   * Can create `Resident` accounts or send resident email invitation links for their assigned communities **only if** explicitly granted permission to do so.
4. **`Resident`:**
   * Cannot self-register publicly.
   * Can create an account **only** via an email invitation link sent by authorized administrative staff for their community.

---

## 6. Subscription Tiers (`Tier`)
Subscription tiers apply exclusively to `Community Admin` accounts:

| Tier | Capabilities |
| :--- | :--- |
| **`Free`** | Default initial tier with limited capabilities. |
| **`Plus`** | Allows managing a single `Community`. |
| **`Pro`** | Allows managing one or more `Community` instances and creating `Community Staff` accounts with granular permissions. |

---

## 7. Functional Modules

### 7.1 Dashboard
* **Multi-Community Selection:** If a `Community Admin` or `Community Staff` user has access to more than one `Community`, signing in must first present a community selector list; choosing a community redirects to that community's `Dashboard`.
* **Financial Summary (Admin / Staff):** Displays:
  * Total outstanding debt across residents.
  * Total payments collected in the current month.
  * Total accumulated payments for the current fiscal year.
* **Financial Reports:** Includes sections for resident debt reports, payment records, and individual resident account statements.
* **Announcements Feed:** Displays the most recent `Announcement` posts published by community administration. Administrators can also publish new announcements directly from the `Dashboard`.

### 7.2 User Profile
* Users can view and update the following fields:
  * Username
  * `phone`
  * `email`
* Assigned `Property` / unit number(s) must be displayed as **read-only**.

### 7.3 Amenity Calendar
* Displays availability and reservations for common-use areas (`Amenity`), respecting any configured restricted days or hours.
* **Approval Workflow:** A `Resident` submits a reservation request; administrative staff (`Community Admin` or authorized `Community Staff`) must approve or reject the request.

### 7.4 Visitor Registration
* A `Resident` can pre-register a visitor or service provider by specifying:
  * Visitor / provider name
  * Date and time window for authorized access
* Upon submission, the system creates a scheduled `Visitor` record and generates a **QR code** for the resident to share with the visitor.
* Doormen or security personnel can scan the QR code through the application to verify and grant entry.
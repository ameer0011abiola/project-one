
PROJECT ONE – DATABASE SCHEMA

1. Purpose

This document defines the initial database structure for Project ONE.

The database must support customers, businesses, business applications, business verification, permissions and independent business workspaces.

2. Users Table

Stores registered platform accounts.

Fields:
- id (Primary Key)
- full_name
- email
- phone_number
- password_hash
- account_status
- created_at
- updated_at

Every user must have a unique account identifier.

Passwords must never be stored as plain text.

3. Customer Profiles Table

Stores customer-specific information.

Fields:
- id (Primary Key)
- user_id (Foreign Key)
- address
- city
- state
- country
- created_at

A customer profile must belong to a registered user.

4. Business Categories Table

Defines the available business categories.

Initial categories:
- Commerce and Merchants
- Professional Services
- Healthcare
- Transportation and Mobility

Fields:
- id (Primary Key)
- category_name
- description
- status
- created_at

Each business must have one approved primary category.

5. Businesses Table

Stores registered business information.

Fields:
- id (Primary Key)
- owner_user_id (Foreign Key)
- category_id (Foreign Key)
- business_name
- business_description
- business_address
- verification_status
- approval_status
- created_at
- updated_at

Every business must have its own unique identifier.

A business must not become active before approval.

6. Business Applications Table

Stores business registration and approval requests.

Fields:
- id (Primary Key)
- user_id (Foreign Key)
- category_id (Foreign Key)
- proposed_business_name
- application_details
- application_status
- reviewed_by
- submitted_at
- reviewed_at

Each business application must be reviewed separately.

A person operating multiple businesses must submit separate applications for each business.

7. Business Memberships Table

Controls which users can access each business.

Fields:
- id (Primary Key)
- business_id (Foreign Key)
- user_id (Foreign Key)
- role_id (Foreign Key)
- membership_status
- created_at

Memberships must be limited to the assigned business.

A user must not automatically receive access to another business simply because they own or manage a different business.

8. Roles and Permissions Tables

Define what each user can do.

Example roles:
- Customer
- Business Owner
- Business Manager
- Business Staff
- Platform Administrator

Permissions must be category-specific and business-specific.

Examples:
- Manage products.
- Manage inventory.
- Manage service bookings.
- Manage transportation services.
- View authorized business records.
- Manage approved staff.

Access must always be checked by the backend.

9. Business Workspaces Table

Provides a separate workspace for every approved business.

Fields:
- id (Primary Key)
- business_id (Foreign Key, Unique)
- workspace_status
- created_at
- updated_at

Every approved business must have its own workspace.

Workspaces must not share private business-management data.

10. Audit Logs Table

Records important activities.

Fields:
- id (Primary Key)
- user_id
- business_id (Nullable)
- action
- resource_type
- resource_id
- timestamp
- additional_details

Important security and administrative actions must be recorded.

11. Security Requirements

1. Enforce role-based access control on the backend.
2. Enforce business-level data isolation.
3. Never trust frontend permissions alone.
4. Verify business approval before granting business access.
5. Keep customer permissions separate from business permissions.
6. Require separate approval for separate businesses.
7. Protect passwords using secure password hashing.
8. Record important administrative actions.
9. Prevent unauthorized access to another business's records.
10. Apply database constraints to protect data integrity.

12. Database Relationships

- One user can have multiple business applications.
- One approved business belongs to one primary category.
- One user can own multiple separately approved businesses.
- One business can have multiple authorized members.
- Each business has one independent workspace.
- One business can have many audit log records.
- One user can have one customer profile.

13. Important Development Rule

Business-category separation and business-level data isolation must be enforced at the database and backend levels.

No business must automatically access another business's private records or management tools.

Project Status

Initial database schema design – Pending technical review and implementation.

## Overview
This module handles user registration, authentication, and automated appointment booking for a vehicle maintenance system. It is built using Oracle PL/SQL procedures and utilizes sequences for auto-generating unique IDs. The system supports three roles: Customer, Worker, and Admin, each with role-based login logic and functionality.

Customers can log in, select a service, and the system will automatically assign an available worker and schedule an appointment. The entire flow is tracked through an audit log for monitoring login attempts and actions.

### Sequences for Auto-Incremented IDs
To ensure the uniqueness and consistency of primary keys across multiple tables, the system uses Oracle Sequences. Each entity—Customer, Worker, Admin, Vehicle, and Audit Log—has its own dedicated sequence. These sequences automatically generate incremented values every time a new record is inserted, eliminating the need for manual ID assignment and reducing the risk of duplication.

```
-- Sequence for Customer IDs
CREATE SEQUENCE customer_seq START WITH 1 INCREMENT BY 1;

-- Sequence for Worker IDs
CREATE SEQUENCE worker_seq START WITH 1 INCREMENT BY 1;

-- Sequence for Admin IDs
CREATE SEQUENCE admin_seq START WITH 1 INCREMENT BY 1;

-- Sequence for Audit_log_id
CREATE SEQUENCE audit_log_seq START WITH 1 INCREMENT BY 1;

-- Sequence for vehicle id
CREATE SEQUENCE vehicle_seq START WITH 1 INCREMENT BY 1;
```
* customer_seq – Generates unique customer_id values.

* worker_seq – Generates unique worker_id values.

* admin_seq – Generates unique admin_id values.

* audit_log_seq – Used to generate log_id entries for the audit trail.

* vehicle_seq – Automatically assigns vehicle_id for newly registered vehicles.

This approach simplifies record management and supports scalability in a multi-user environment.

### Registration Procedure (register_user)
This procedure allows dynamic user registration for Customer or Worker roles.

Key Steps:
1. Role Identification: Fetch the corresponding role_id from the user_role table using the provided role name.

1. User Insertion:

    * For Customers, a new row is inserted into the customer table using customer_seq.

    * For Workers, a new row is inserted into the worker table using worker_seq.

1. The system commits the transaction and outputs the generated ID.

    * Login & Appointment Booking (user_login_and_select_service)

This unified procedure handles login logic for all roles and performs appointment creation for customers.

### Role-Based Flow:
1. Customer:

    * Verifies email or ID and password.

    * Validates the selected service_id.

    * Retrieves the customer’s vehicle from the vehicle table.

    * Finds an available worker for that service.

    * Creates an appointment record using the next appointment_id.

    * Displays the appointment and assigned worker ID.

1. Worker:

    * Authenticates using email or worker ID and password.

    * Displays a success/failure message.

1. Admin:

    * Validates against the admin table using username or email and password.

    * Displays admin login success or error message.

**Additional:**
Every login or action is recorded in the audit_log table with status, role, and action details.
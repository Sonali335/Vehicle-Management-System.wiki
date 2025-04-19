### Overview
This module handles user registration, login, deletion, and update functionalities for Customers, Workers, and the Admin. The system uses sequences for generating unique user IDs and logs each action in the audit_log table for traceability.

### Basic Workflow
1. **User Registration**
   * New users (Customer, Admin, Worker) are added using the register_new_user procedure.

   * The procedure inserts data into the appropriate table and assigns a unique ID using sequences.

   * All actions are logged in the audit_log table for auditing purposes.

1. **User Login**
   * The login_a_user procedure is used for user authentication.

   * The procedure checks the credentials against the respective tables (Customers, Admins, Workers).

   * If the login is successful, a record is inserted into the audit_log table with the status "Success".

   * If the login fails, the attempt is logged as "Failed".

1. **User Deletion**
   * The delete_user_account procedure allows Admin to delete any user (Customer, Admin, Worker).

   * It deletes the corresponding record from the relevant table and logs the action into the audit_log table.

1. **User Update**
   * The update_user_info procedure is used to update user details such as name, email, phone number, and address.

   * The procedure handles each user type (Customer, Admin, Worker) and logs the updates in the audit_log table.

### Sequences Used
To ensure unique identifiers for users, the following sequences are used:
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

* customer_seq: Automatically generates unique IDs for customers.

* worker_seq: Automatically generates unique IDs for workers.

* admin_seq: Automatically generates unique IDs for admins.

* vehicle_seq: Generates unique IDs for vehicles.

* audit_log_seq: Generates unique IDs for audit logs.

### Stored Procedures
1. **register_new_user**
This procedure registers new users and assigns them to the correct role (Customer, Admin, or Worker). It ensures that users are added with the correct attributes based on their role and logs the registration action into the audit_log table.

1. **login_a_user**
This procedure validates user credentials and logs the login attempt in the audit_log table. It checks the customer, admin, or worker table for matching credentials, and if successful, logs the login as "Success." A failed login attempt is also logged.

1. **delete_user_account**
This procedure deletes a user by ID and role. It removes the user from the corresponding table (Customer, Admin, or Worker) and logs the deletion in the audit_log table for audit purposes.

1. **update_user_info**
This procedure updates user information such as name, email, phone number, and address. It works for different user roles and logs the update action into the audit_log table.

### Audit Logging
Every important action, such as registration, login, update, and deletion, is logged in the audit_log table. The log includes:

* log_id: A unique ID for the log entry.

* action_type: The type of action (e.g., "Login", "Delete").

* action_details: A detailed description of the action.

* action_date: The date and time of the action.

* status: The status of the action (e.g., "Success", "Failed").

* user_type: The type of user involved in the action (Customer, Admin, Worker).

* role_id: The role ID associated with the action.


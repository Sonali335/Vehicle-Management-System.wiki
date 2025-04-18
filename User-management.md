1. register_new_user
This procedure handles the registration of new users in the system. It dynamically inserts data into the appropriate table—customer, admin, or worker—based on the provided role_id.

If the user is a Customer (role_id = 2), it stores their personal information and password into the customer table.

If the user is an Admin (role_id = 1), it expects a username and stores the data in the admin table.

If the user is a Worker (role_id = 3), it expects a service_id and stores their details in the worker table.

After successful registration, the procedure logs the action in the audit_log table for tracking purposes. The status of the action is set to 'Active', and the type of user (Admin, Customer, or Worker) is recorded using the user_type field.

2. login_a_user
This procedure manages user authentication across all roles—customers, admins, and workers.

It first checks if the email and hashed password match an entry in the customer table. If successful, it logs the login event in audit_log and exits.

If not found, it attempts the same validation for the admin table, and then the worker table.

If none of these checks return a match, it logs a failed login attempt with the provided email and sets the status to 'Failed'.

This layered checking ensures that each role is independently validated, and all login activity—successful or failed—is recorded in the audit trail for monitoring and security.

3. update_user_info
This procedure allows the updating of user information depending on their role.

For a Customer, it updates their name, email, phone number, and address in the customer table.

For an Admin, it updates the username (as a combination of first and last name), email, and phone.

For a Worker, it updates the name, email, and phone fields.

Each update is logged in the audit_log with an action type of 'Update', showing who was updated and including their email. The update is committed once complete.

4. delete_user_account
This procedure is used to permanently delete a user account from the system.

Based on the p_user_type, it deletes the corresponding record from customer, admin, or worker.

The action is then logged in audit_log, stating which user ID was removed and from which category. This ensures a traceable audit trail even after deletion.

Like the other procedures, it uses a generic structure to handle multiple user types and maintains data integrity through consistent logging.


1. user_role
This table defines various roles in the system such as "Customer", "Admin", or "Worker". Each role has a unique ID, a name, and a description explaining its purpose in the application.

2. customer
Stores information related to customers including their names, contact details, address, and a hashed password for authentication. Each customer may also be associated with a role through the role_id foreign key, linking them to the user_role table.

3. vehicle
Keeps track of vehicles owned by customers. For each vehicle, it records details such as make, model, year, VIN (Vehicle Identification Number), and license plate number. Every vehicle is linked to a specific customer.

4. service
Lists the services that the business provides, such as maintenance, oil change, inspection, etc. Each service has a name, description, price, and estimated duration in minutes.

5. worker
Contains information about service workers or technicians. It includes their names, contact details, and login credentials. Each worker may specialize in a particular service, linked through service_id, and has an associated role defined in the user_role table.

6. service_record
This table logs completed services performed on vehicles. It connects a vehicle, a service, and the worker who performed it. Additionally, it records the date and time the service was performed and its current status.

7. appointment
Handles bookings made by customers. Each appointment is linked to a customer, a vehicle, a service, and a worker assigned to handle it. It also includes the date/time of the appointment and its status (e.g., Scheduled, Completed, or Cancelled).

8. supplier
Stores information about suppliers who provide inventory items. It includes the supplier's name, a contact person, email, phone number, and address.

9. inventory_item
Tracks items in stock used for services, such as spare parts or tools. Each item is linked to a supplier and includes fields to monitor stock levels and define minimum stock requirements.

10. service_inventory
A bridge table that links service_record entries with the inventory_items used in those services. It records how much of each item was used for a specific service. This helps in inventory tracking and cost management.

11. admin
Stores admin user details including username, hashed password, contact info, and a status flag (e.g., Active). Like customers and workers, admins also have a role_id to define their permissions and responsibilities.

12. payment
Keeps a record of all payments made for appointments. It includes the amount paid, date of payment, payment method, and status. Each payment is linked to an appointment.

13. invoice
Represents billing documents generated for payments. Each invoice is associated with a payment and includes an invoice number, the issue date, total amount, and current status (e.g., Paid, Unpaid).

14. audit_log
Used to track and log system activities for auditing purposes. It records the type of action, a short description, timestamp, status, and identifies whether the action was done by a customer, worker, or admin. It also includes the role involved for better context.


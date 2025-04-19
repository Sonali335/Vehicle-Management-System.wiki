### **Customer & Vehicle Database**

**Customer Table:** Stores customer details such as name, email, and address. The role_id foreign key links to the user_role table to indicate the customer.

**Vehicle Table:** Each vehicle is associated with a customer_id foreign key to link it to the relevant customer. This allows the system to track which customer owns which vehicle.

**Relationship:**

A customer can own multiple vehicles (one-to-many relationship between customer and vehicle).


### **Service & Appointment Management**
**Service Table:** Defines various types of services, including service name, description, price, and duration.

**Worker Table:** Contains worker details (e.g., name, contact info) and references a service_id foreign key to specify which service each worker specializes in.

**Service Record Table:** Contains a record of a specific service performed on a vehicle, including the vehicle_id, service_id, worker_id, and service_date. This is linked to worker, vehicle, and service tables.

**Appointment Table:** Tracks when customers schedule services for their vehicles. It includes the customer_id, vehicle_id, service_id, worker_id, and the appointment date. This links the appointment to a specific customer, vehicle, service, and worker.

**Relationship:**

A worker can perform multiple services, but each service_record links a specific worker to a particular vehicle and service.
An appointment links customers, vehicles, services, and workers, ensuring that when a customer books an appointment, the system knows who will perform the service.

### **Inventory Management**
**Inventory Item Table:** Stores information about parts or inventory items such as part name, supplier, quantity in stock, and minimum stock level.

**Supplier Table:** Contains information about suppliers who provide parts or inventory items, including name, contact details, and address.

**Service Inventory Table:** A many-to-many relationship between service_record and inventory_item, which keeps track of which inventory items (e.g., parts) are used in a specific service and in what quantity.

**Relationship:**

Inventory items are linked to suppliers, which means each inventory item has a supplier, and the system can track where each part comes from.
The service_inventory table links service records to the inventory items used during a service (many-to-many relationship).

**Use Case:**

The system maintains inventory levels of parts and items, which are consumed when services are performed on vehicles.
Low stock alerts or inventory management can be implemented through triggers or procedures in PL/SQL (e.g., when stock levels fall below a threshold).

### **Payment & Invoice Processing**
**Payment Table:** Contains records of payments made by customers, linked to a specific appointment. This table stores the amount paid, payment method, and payment status.

**Invoice Table:** Each payment can generate an invoice, which contains details such as invoice number, issue date, total amount, and payment status.

**Relationship:**

A payment is associated with an appointment.
An invoice is generated for a payment to track the details of the transaction.

**Use Case:**

When a customer pays for a service, the payment record is created.
The system generates an invoice after the payment is processed.
The payment and invoice are tracked for auditing and reporting purposes.

### **Security & User Management**
**Admin Table:** Admin users can have role-based access control, where the role_id links to the user_role table, and stores the username, password hash, status, and contact information for the admin.

**User Role Table:** Stores roles such as Admin, Worker, and Customer, defining their permissions and access levels in the system.

**Relationship:**

Admins and workers both have roles defined in the user_role table to control access to system functionalities.
Customers also have a role (role_id) linked to their account for managing permissions (though typically, customers have fewer permissions than workers or admins).

Role-based access control ensures that only authorized users (admins, workers) can access sensitive data or perform certain actions like updating vehicle records, making payments, etc.
User authentication and secure password storage mechanisms are implemented to protect user data.

### **Error Handling & Logging**
**Audit Log Table:** This table keeps track of all changes made by admin users, such as updates or deletions of data. This helps with auditing and maintaining the integrity of the system.

**Relationship:**

Audit logs are linked to admin users (user_id foreign key).
The audit_log table helps track actions performed by admins or other authorized users to ensure that any data modifications are logged and can be reviewed.
If an error occurs (e.g., invalid data entered), the system can use PL/SQL exception handling to ensure that appropriate actions are taken (e.g., rolling back a transaction).

### PL/SQL Features for System Workflow:
Here are some specific functionalities that you can develop with PL/SQL to support the workflow:

**Stored Procedures and Functions:**

Use stored procedures to process services, generate invoices, and handle payments. For example, a procedure that updates inventory levels when a service is completed.

**Triggers:**

Triggers can be used for event-based automation, such as sending low stock alerts when inventory levels fall below the minimum threshold, or automatically updating the service status when a payment is received.

**Error Handling:**

Implement exception handling in your PL/SQL code to handle errors, such as invalid data, and ensure that transactions are rolled back when necessary.



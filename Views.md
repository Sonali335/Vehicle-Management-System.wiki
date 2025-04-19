### Overview of Views
The views you created allow easy access to the most important aspects of the system, including service popularity, worker schedules, customer appointments, and inventory status. These views aggregate and display data from multiple tables, making it easier to manage the system.

### Service Popularity View (vw_service_popularity)
This view calculates how popular each service is by counting the number of appointments for each service. It helps in identifying which services are most booked.

```
CREATE OR REPLACE VIEW vw_service_popularity AS
SELECT 
    s.service_id,
    s.service_name,
    COUNT(a.appointment_id) AS times_booked
FROM service s
LEFT JOIN appointment a ON s.service_id = a.service_id
GROUP BY s.service_id, s.service_name
ORDER BY times_booked DESC;
```
**Columns:**

* service_id: ID of the service.

* service_name: Name of the service.

* times_booked: Number of times the service has been booked.

**Purpose:**
This view helps to identify the most popular services by showing how often each service has been booked. It can be useful for business analysis and decision-making.

### Worker Schedule View (vw_worker_schedule)
This view displays the schedule of workers, showing the appointments assigned to each worker, including the appointment date and status.

```
CREATE OR REPLACE VIEW vw_worker_schedule AS
SELECT 
    w.worker_id,
    w.first_name || ' ' || w.last_name AS worker_name,
    a.appointment_id,
    TO_CHAR(a.appointment_date, 'YYYY-MM-DD') AS appointment_date,
    a.status AS appointment_status
FROM worker w
JOIN appointment a ON w.worker_id = a.worker_id;
```
**Columns:**

* worker_id: ID of the worker.

* worker_name: Name of the worker.

* appointment_id: ID of the appointment.

* appointment_date: Date of the appointment (formatted).

* appointment_status: Current status of the appointment (e.g., "Completed", "Pending").

**Purpose:**
This view is useful for scheduling and tracking workers' appointments. It can help workers and managers see which appointments they are assigned to.

### Customer Appointments View (vw_customer_appointments)
This view shows all the appointments made by customers, including the customer details, vehicle information, service type, and appointment status.

```
CREATE OR REPLACE VIEW vw_customer_appointments AS
SELECT 
    c.customer_id,
    c.first_name || ' ' || c.last_name AS customer_name,
    a.appointment_id,
    v.vehicle_id,
    s.service_name,
    TO_CHAR(a.appointment_date, 'YYYY-MM-DD') AS appointment_date,
    a.status
FROM customer c
JOIN appointment a ON c.customer_id = a.customer_id
JOIN vehicle v ON a.vehicle_id = v.vehicle_id
JOIN service s ON a.service_id = s.service_id;
```
**Columns:**

* customer_id: ID of the customer.

* customer_name: Name of the customer.

* appointment_id: ID of the appointment.

* vehicle_id: ID of the vehicle associated with the appointment.

* service_name: Name of the service booked.

* appointment_date: Date of the appointment (formatted).

* appointment_status: Status of the appointment.

**Purpose:**
This view provides an overview of all customer appointments, allowing for easy access to customer and vehicle information along with appointment details. It’s helpful for customer service or management to review all upcoming and past appointments.

### Inventory Status View (inventory_stock_status)
This view shows the current stock status of inventory items, indicating whether the stock level is sufficient or low.

```
CREATE OR REPLACE VIEW inventory_stock_status AS
SELECT 
    inventory_item_id,
    supplier_id,
    quantity_in_stock,
    minimum_stock_level,
    CASE 
        WHEN quantity_in_stock < minimum_stock_level THEN 'LOW'
        ELSE 'SUFFICIENT'
    END AS stock_status
FROM inventory_item;
```
**Columns:**

* inventory_item_id: ID of the inventory item.

* supplier_id: ID of the supplier for the item.

* quantity_in_stock: Current stock level of the item.

* minimum_stock_level: Minimum required stock level.

* stock_status: Indicates if the stock is "LOW" or "SUFFICIENT".

**Purpose:**
This view is useful for inventory management, helping to quickly identify which items are running low on stock and need to be reordered. This can aid in proactive inventory control.
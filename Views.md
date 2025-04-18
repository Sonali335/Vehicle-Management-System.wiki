1. vw_service_popularity
This view provides an overview of how popular each service is, based on the number of appointments it has been booked for. It retrieves each service's name along with the total count of associated appointments. Services are listed in descending order of their booking frequency, making it useful for identifying top-performing services.

2. vw_worker_schedule
This view displays the schedules of all workers by showing each worker's full name alongside their upcoming appointments. It includes the appointment ID, the date (formatted as YYYY-MM-DD), and the current status of the appointment. This view is helpful for quickly checking a worker’s workload and availability.

3. vw_customer_appointments
This view summarizes all appointments made by customers. It shows each customer's full name, their related vehicle, the service booked, appointment date, and status. It's a consolidated view useful for customer service inquiries, history lookups, or generating appointment summaries.

4. inventory_stock_status
This view is used to monitor the inventory levels of items used in services. It shows the current stock, the minimum required level, and provides a status label — either 'LOW' if the stock is below minimum or 'SUFFICIENT' otherwise. This helps staff keep track of supplies and reorder when necessary.


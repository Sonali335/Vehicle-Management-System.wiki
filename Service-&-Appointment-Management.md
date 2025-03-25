**Workflow Overview for Service & Appointment Management**
1. Service Scheduling and Tracking:
The service appointment process will be structured as follows:
Customer initiates a service request: A customer books an appointment for their vehicle for a specific service (e.g., oil change, brake repair, etc.).
Appointment Confirmation: After the service is scheduled, the system will confirm the appointment and assign the service to a specific worker (mechanic).
Tracking the Service: We will track the status of the service (e.g., Pending, In Progress, Completed) using the appointment table.
Service Record Creation: Once the service is completed, a service record will be generated to keep track of the specific service performed, the assigned worker, and the status of the service.

2. Assigning Service Tasks to Mechanics:
Each appointment will be assigned to a worker (mechanic). Workers will have to have a specific role to handle service tasks. The system will check whether the worker is available and then assign them accordingly.

Schema Overview:
We have the following tables relevant to Service & Appointment Management:
service: Contains information about the services offered (e.g., oil change, tire replacement).
appointment: Stores information about the appointment booked by the customer.
worker: Contains details of workers (mechanics) available for appointments.
service_record: Logs the actual service performed on the vehicle during the appointment.
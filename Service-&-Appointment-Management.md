### Overview
This module manages customer appointments for vehicle servicing. It includes logic for scheduling appointments, checking statuses, marking services as complete, and maintaining logs to track important changes. The goal is to ensure that appointments are booked without conflicts and every action is tracked for auditing.

### Basic Workflow
1. Customer requests a service for a vehicle.

1. System checks:

    * If the vehicle really belongs to the customer.

    * If the assigned worker is available at that time.

1. If valid, appointment is created with status “Scheduled.”

1. An entry is also logged in the audit_log table for tracking.

1. Later, staff can update the appointment status to “Completed.”

1. Customers or staff can check the appointment status anytime using a function.

### Procedures & Functions Explained
**book_appointment(...)**
1. This procedure is used when a customer books a new service. It first checks two things:

    * The vehicle ID matches the customer.

    * The worker is not already busy at that time.

1. If both are okay, it inserts a new row in the appointment table with the status “Scheduled.”
1. It also logs the action in the audit_log table so there's a record of it.

1. If the vehicle is not found or the worker is already booked, it throws an error.

**get_appointment_status(p_appointment_id)**
1. This function takes an appointment ID and returns the status (like "Scheduled" or "Completed").
1. It’s helpful for checking progress.

    * If the ID doesn’t exist, it returns "Appointment not found".

    * If something goes wrong in the backend, it returns a general error message.

1. This is mainly for display or reporting purposes.

**complete_service_appointment(p_appointment_id)**
1. This procedure is used after a service has been provided. It updates the appointment status from "Scheduled" to "Completed".

    * If the update is successful, it confirms the action.

    * If something goes wrong (like the appointment doesn't exist), it rolls back and prints an error.

1. No separate logging is done here, but it ensures only appointments that are in the correct state get completed.
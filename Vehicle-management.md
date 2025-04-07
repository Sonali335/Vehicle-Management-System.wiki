## Overview
This document provides an overview and details of the procedures, functions, and triggers used to manage vehicles within a vehicle maintenance and management system.

### Add Vehicle

  **Procedure Name:** add_vehicle

  **Purpose:** Adds a new vehicle to the system for a specific customer.

**Parameters:**
* p_customer_id (NUMBER): The ID of the customer.

* p_make (VARCHAR2): The make of the vehicle.

* p_model (VARCHAR2): The model of the vehicle.

* p_year (NUMBER): The year of the vehicle.

* p_vin_number (VARCHAR2): The Vehicle Identification Number (VIN).

* p_license_plate (VARCHAR2): The license plate of the vehicle.

**Steps:**

1. Validate Customer: Ensure the customer exists in the customer table by checking the customer_id.

1. Generate Vehicle ID: Use a sequence (vehicle_seq) to generate a new vehicle ID.

1. Insert Vehicle: Insert the vehicle details into the vehicle table.

1. Commit: Commit the transaction.

1. Audit Logging: (handled by triggers) Track the action in the audit_log.

Test Example:
```
SET SERVEROUTPUT ON;
BEGIN
    add_vehicle(2, 'Toyota', 'Corolla', 2025, 'VIN12345', 'PB31');
END;
/
```
**Trigger for Unique License Plate Per Customer:**

* Ensures that a customer cannot have multiple vehicles with the same license plate.

* Trigger Name: trg_unique_plate_per_customer

* Fires: Before INSERT or UPDATE on the vehicle table.

* Action: Raises an error if a duplicate license plate exists for the same customer.

Test Example:
```
BEGIN
    add_vehicle(1, 'Honda', 'Civic', 2021, 'VIN67890', 'ABC123');
END;
/
```
**Prevent Vehicle Deletion with Appointments**

* Trigger Name: trg_prevent_vehicle_delete_with_appointments

* Fires: Before DELETE on the vehicle table.

* Action: Prevents the deletion of a vehicle if there are any associated appointments.

### Get Vehicles by Customer ID

**Function Name:** get_vehicles_by_customer

**Purpose:** Retrieves all vehicles associated with a specific customer.

**Parameters:** p_customer_id (NUMBER): The customer’s ID.

**Return Type:** SYS_REFCURSOR (A cursor containing the vehicle records).

Test Example:
```
SET SERVEROUTPUT ON;
DECLARE
    v_cursor SYS_REFCURSOR;
    v_vehicle_id vehicle.vehicle_id%TYPE;
    v_customer_id vehicle.customer_id%TYPE;
    v_make vehicle.make%TYPE;
    v_model vehicle.model%TYPE;
    v_year vehicle.year%TYPE;
    v_vin vehicle.vin_number%TYPE;
    v_license_plate vehicle.license_plate%TYPE;
BEGIN
    v_cursor := get_vehicles_by_customer(2);

    LOOP
        FETCH v_cursor INTO 
            v_vehicle_id, 
            v_customer_id, 
            v_make, 
            v_model, 
            v_year, 
            v_vin, 
            v_license_plate;
        EXIT WHEN v_cursor%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE('Vehicle ID: ' || v_vehicle_id ||
                             ', Customer ID: ' || v_customer_id ||
                             ', Make: ' || v_make ||
                             ', Model: ' || v_model ||
                             ', Year: ' || v_year ||
                             ', VIN: ' || v_vin ||
                             ', License Plate: ' || v_license_plate);
    END LOOP;
    CLOSE v_cursor;
END;
/
```
### Get Service History for a Vehicle

**Function Name:** get_service_history

**Purpose:** Retrieves the service history for a given vehicle.

**Parameters:** p_vehicle_id (NUMBER): The ID of the vehicle.

**Return Type:** SYS_REFCURSOR (A cursor containing the service records for the vehicle).

Test Example:
```
SET SERVEROUTPUT ON;
DECLARE
    v_cursor SYS_REFCURSOR;
    v_service_date service_record.service_date%TYPE;
    v_service_name service.service_name%TYPE;
    v_price service.price%TYPE;
    v_worker_name worker.first_name%TYPE;
BEGIN
    v_cursor := get_service_history(101);  -- Example vehicle_id

    LOOP
        FETCH v_cursor INTO v_service_date, v_service_name, v_price, v_worker_name;
        EXIT WHEN v_cursor%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE('Service Date: ' || v_service_date || 
                             ', Service: ' || v_service_name || 
                             ', Price: ' || v_price || 
                             ', Worker: ' || v_worker_name);
    END LOOP;
    CLOSE v_cursor;
END;
/
```
### Complete Service
**Procedure Name:** complete_service

**Purpose:** Marks a service as completed for a given appointment.

**Parameters:** p_appointment_id (NUMBER): The ID of the appointment.

**Steps:**
1. Fetch details (vehicle_id, service_id, worker_id) from the appointment.

1. Insert a record into service_record with status 'Completed'.

1. Update the appointment status to 'Completed'.

### Delete Vehicle (Only if No Service Records)

**Procedure Name: **delete_vehicle

**Purpose: **Deletes a vehicle from the system if there are no service records associated with it.

**Parameters:** p_vehicle_id (NUMBER): The ID of the vehicle.

**Steps:**
1. Check if there are any service records associated with the vehicle.

1. If no service records exist, delete the vehicle.

1. If service records exist, raise an error.

### Error Handling:

* Customer Validation: If the provided customer_id doesn't exist, an error message is shown.

* License Plate Uniqueness: A check is in place to prevent duplicate license plates for the same customer.

* Vehicle Deletion with Appointments: A trigger prevents deletion of vehicles that have associated appointments.

### Audit Logs:
The system tracks changes to the vehicle table (inserts, updates, deletes) and stores them in the audit_log table for security and tracking purposes.

**Conclusion:**
This system enables effective management of vehicle data, ensuring consistency and integrity, while also providing a robust mechanism for auditing changes and preventing erroneous actions (like deleting vehicles with associated appointments).
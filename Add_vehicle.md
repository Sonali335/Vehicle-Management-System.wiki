## Overview
The add_vehicle procedure is designed to add a new vehicle for an existing customer in the vehicle table. It ensures that the provided customer ID exists in the customer table and inserts the vehicle information, such as make, model, year, VIN number, and license plate, into the vehicle table. The procedure also generates a new vehicle ID using a sequence (vehicle_seq) and commits the transaction after successful insertion.

## Breakdown of the Procedure
### Inputs:
* p_customer_id (NUMBER): The unique identifier of the customer to whom the vehicle will be assigned.

* p_make (VARCHAR2): The make (brand) of the vehicle.

* p_model (VARCHAR2): The model of the vehicle.

* p_year (NUMBER): The manufacturing year of the vehicle.

* p_vin_number (VARCHAR2): The Vehicle Identification Number (VIN), a unique code to identify the vehicle.

* p_license_plate (VARCHAR2): The vehicle's license plate number.

### Steps:
1. Check if the Customer Exists:

   * The procedure starts by verifying if the provided p_customer_id exists in the customer table. This is done by counting the number of entries for the given customer_id.

   * If the customer does not exist (i.e., v_customer_count = 0), an error message is displayed, and the procedure exits early.

1. Generate Vehicle ID:

   * A new vehicle ID is generated using the vehicle_seq.NEXTVAL sequence. This ensures that each vehicle gets a unique ID.

1. Insert Vehicle into vehicle Table:

   * If the customer exists, the procedure proceeds to insert a new record into the vehicle table with the provided details: customer_id, make, model, year, vin_number, and license_plate. The vehicle_id is assigned from the sequence generated earlier.

1. Commit the Transaction:

   * After the insertion, the procedure commits the transaction, making the changes permanent in the database.

1. Error Handling:

   * In case of any errors during the execution, the procedure will capture the exception, display the error message using SQLERRM, and roll back any changes made during the transaction to ensure data consistency.

1. Success Message:

   * If the vehicle is successfully added, a confirmation message is printed, including the newly generated vehicle_id.
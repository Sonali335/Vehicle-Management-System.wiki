## Overview
The Inventory Management Module ensures efficient tracking of stock levels and supplier relationships within the Vehicle Maintenance & Service Management System. This module includes automated ID generation using sequences, initial data population, stock management procedures, real-time low stock alerts, and stock level monitoring through a user-defined function.

### Sequences Creation:
To uniquely identify each supplier and inventory item, we have defined the following sequences:
```
CREATE SEQUENCE supplier_seq START WITH 1 INCREMENT BY 1;
-- Sequence for Inventory Item IDs
CREATE SEQUENCE inventory_item_seq START WITH 1 INCREMENT BY 1;
--Sequence used to generate the log_id
CREATE SEQUENCE audit_log_seq START WITH 1 INCREMENT BY 1 NOCACHE;
```
* supplier_seq: Generates unique IDs for suppliers.

* inventory_item_seq: Used to assign auto-incremented IDs to inventory items.

* audit_log_seq: Creates unique IDs for audit log entries, used especially during stock alerts.

These sequences help maintain data consistency and streamline insert operations without manual ID tracking.

### Inserting Supplier Data:

Multiple suppliers are added to the supplier table with details like name, contact person, email, phone, and address.

### Inserting Inventory Data:

Several inventory items were inserted using the inventory_item_seq.NEXTVAL sequence for unique IDs. Each item includes the supplier_id, quantity in stock, and its minimum stock threshold. This structure allows the system to identify items running low and trigger appropriate alerts.

### Stored Procedure for Adding Inventory:
This procedure automates the process of adding new inventory items. It:
```
CREATE OR REPLACE PROCEDURE add_inventory_item(
    p_supplier_id NUMBER,
    p_quantity NUMBER,
    p_min_stock NUMBER
) AS
    v_new_id NUMBER;
BEGIN
    -- Generate new Inventory Item ID
    SELECT inventory_item_seq.NEXTVAL INTO v_new_id FROM dual;

    -- Insert the new inventory item
    INSERT INTO inventory_item (inventory_item_id, supplier_id, quantity_in_stock, minimum_stock_level)
    VALUES (v_new_id, p_supplier_id, p_quantity, p_min_stock);

    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Inventory item added successfully with ID: ' || v_new_id);
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

1. Fetches the next available ID from the sequence.

1. Inserts the item with given supplier ID, quantity, and minimum stock level.

1. Commits the transaction.

1. Outputs a success message or error details if something fails.

This encapsulates the logic and ensures reusability across modules needing item addition

### Stored Procedure for Updating Stock:
This procedure updates the quantity of a specified inventory item:
```
--Procedure to Update Stock Levels
CREATE OR REPLACE PROCEDURE update_stock(
    p_inventory_item_id NUMBER,
    p_new_quantity NUMBER
) AS
BEGIN
    -- Update the inventory quantity
    UPDATE inventory_item
    SET quantity_in_stock = p_new_quantity
    WHERE inventory_item_id = p_inventory_item_id;

    COMMIT;
    DBMS_OUTPUT.PUT_LINE('Stock updated successfully for item ID: ' || p_inventory_item_id);
EXCEPTION
    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

1. Accepts the item ID and new quantity.

1. Updates the quantity_in_stock column.

1. Commits the changes and shows feedback to the user.

It also interacts with the low stock alert trigger if applicable.

### Trigger for Low Inventory Alerts:

This trigger automatically fires after any update on the inventory_item table. If the new quantity falls below the minimum stock level, it:
```
-- Trigger for Low Inventory Alerts  
CREATE OR REPLACE TRIGGER trg_low_stock_alert
AFTER UPDATE ON inventory_item
FOR EACH ROW
WHEN (NEW.quantity_in_stock < NEW.minimum_stock_level)
BEGIN
    INSERT INTO audit_log (log_id, action_type, action_details, action_date, status,user_type,role_id)
    VALUES (
        audit_log_seq.NEXTVAL,  
        'LOW_STOCK_ALERT',
        'Inventory Item ID ' || :NEW.inventory_item_id || ' is below minimum stock level!',
         SYSDATE,
        'Active',
        'Customer', 
        NULL 
    );

    DBMS_OUTPUT.PUT_LINE('ALERT: Inventory Item ID ' || :NEW.inventory_item_id || ' is running low on stock!');
END;
/
```

1. Inserts an alert entry in the audit_log table.

1. Logs a message to notify that the stock is running low.

This ensures real-time stock monitoring and acts as an early warning system for the admin or inventory manager.

### Function to Check Stock Levels:

The function check_stock_level takes an inventory item ID and returns:

* Current stock level if found.

* -1 if the item is not found.

* -2 in case of any unexpected errors.

This function can be used to quickly check availability or integrate into frontend dashboards or other business logic

### Testing the Inventory Management:

Several test blocks are provided to test the functionalities:

**Adding Items:** The procedure add_inventory_item(2, 40, 10) was executed to add a new item for Supplier ID 2 with 40 units in stock.

**Updating Stock:**
Stock for item ID 41 was updated to 9, which is below its minimum level—automatically triggering the low stock alert via the trigger.

**Checking Stock Level:**
A query like SELECT check_stock_level(17) FROM dual; returns the current stock for a given item ID, useful for quick lookups.
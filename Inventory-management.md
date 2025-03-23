**Sequences Creation:**

Sequences are created for generating unique IDs automatically for suppliers, inventory items, and audit logs. Each time a new record is added, these sequences ensure the IDs are unique.

**Inserting Supplier Data:**

Multiple suppliers are added to the supplier table with details like name, contact person, email, phone, and address.

**Inserting Inventory Data:**

Inventory items are inserted into the inventory_item table with details like supplier_id, quantity_in_stock, and minimum_stock_level. Some inventory items have low stock to trigger alerts later.

**Stored Procedure for Adding Inventory:**

A procedure is created to add new inventory items. It generates a new item ID using the sequence, inserts the data, and commits the changes.

**Stored Procedure for Updating Stock:**

A procedure updates the stock quantity of an existing inventory item. It commits the changes and outputs a success message.

**Trigger for Low Inventory Alerts:**

A trigger is set up to run after an inventory item is updated. If the new stock quantity is below the minimum stock level, an alert is logged in the audit_log table, and a message is displayed.

**Function to Check Stock Levels:**

A function is created to check the current stock level of an inventory item by querying the inventory_item table. It returns the stock level or error codes if the item isn’t found or another error occurs.

**Testing the Inventory Management:**

Several test blocks are provided to test the functionalities:

*Adding a new inventory item.

*Updating the stock quantity to trigger the low stock alert.

*Checking the stock level of a specific inventory item.
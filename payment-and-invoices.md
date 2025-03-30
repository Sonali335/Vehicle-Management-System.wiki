1. Sequence Creation for Payment and Invoice IDs
Purpose:
Before you start inserting payments and invoices, sequences are used to automatically generate unique IDs for the payment and invoice records. This helps in ensuring that each payment and invoice has a distinct identifier, which is essential for tracking and managing the records efficiently.

seq_payment: Generates a unique ID for each payment.

seq_invoice: Generates a unique ID for each invoice.

2. Add Payment (Procedure)
Purpose:
The add_payment procedure is responsible for creating a new payment when a customer makes a payment for a service appointment.

Workflow:

Insert Payment Record:

The procedure receives parameters like the appointment ID, amount paid, and payment method.

It inserts the payment details (e.g., amount, payment method, status) into the payment table, using the seq_payment sequence to auto-generate the payment ID.

The initial status of the payment is set to "Completed" (indicating the payment was successful).

Trigger Activation (Invoice Creation):

Once the payment is inserted, a trigger (trg_create_invoice) is automatically activated.

This trigger generates an invoice, linking it to the payment by referencing the payment ID.

The invoice is created with a unique invoice number, and its status is initially set to "Unpaid" until it’s processed further.

3. Get Total Payments for a Customer (Function)
Purpose:
The get_total_payments function calculates the total amount paid by a specific customer, based on all the payments they have made for their appointments.

Workflow:

The function receives a customer ID and sums up the amount paid from all the payments linked to that customer’s appointments.

It returns the total amount paid by the customer.

4. Update Payment Status (Procedure)
Purpose:
The update_payment_status procedure allows administrators to update the payment status for any specific payment record.

Workflow:

Update Payment Status:

The procedure receives payment ID and new status (e.g., "Pending", "Completed", "Failed").

It updates the payment status in the payment table to reflect the current state of the transaction.

5. Log Payment Status Changes (Trigger)
Purpose:
Whenever the status of a payment is updated (e.g., from "Pending" to "Completed"), the trg_log_payment_update trigger automatically logs the change in the audit_log table.

Workflow:

This trigger captures the old status and new status of the payment.

It inserts a record into the audit_log, storing details like the payment ID, status change, timestamp, and admin role. This ensures that all payment status changes are logged for audit purposes.

6. Refund Payment (Procedure)
Purpose:
The refund_payment procedure is used to handle payment refunds in case of errors, cancellations, or disputes.

Workflow:

Update Payment Status:

The procedure receives the payment ID of the payment to be refunded.

It updates the payment status to "Refunded" in the payment table.

Update Invoice Status:

The corresponding invoice status is also updated to "Cancelled" to reflect that the payment was reversed.

General Flow of Operations:
A customer makes a payment for a service appointment.

Payment is recorded in the payment table.

Invoice is generated automatically via a trigger once the payment is successfully recorded.

Payment status updates (e.g., from "Pending" to "Completed" or "Failed") can be done manually or automatically, triggering audit logs to maintain a record of all changes.

Refunds are processed by changing the payment status to "Refunded" and the invoice status to "Cancelled."
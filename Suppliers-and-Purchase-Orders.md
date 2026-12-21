# Suppliers and purchase orders

Purchasing records cover simple supplier records and lightweight purchase orders whose lines order asset models or cable lengths. Receiving a line opens the relevant stock intake form pre-filled with the supplier and order. Viewing needs `purchasing.read`; creating, editing and receiving need `purchasing.write`.

## Suppliers

**Commercial -> Suppliers** (`/suppliers`) lists suppliers. A supplier stores a unique name plus optional contact name, email (validated when present), phone, address and notes. A supplier page lists that supplier's purchase orders.

## Purchase orders

**Commercial -> Purchase orders** (`/purchase-orders`) lists orders. An order has:

| Field | Meaning |
|-------|---------|
| `orderNumber` | unique |
| `supplierId` | required |
| `companyId` | issuing/receiving company; its branding is used on the PDF |
| `orderDate` | date |
| `expectedDate` | optional |
| `status` | Draft, Sent, Part Received, Received, Cancelled |
| `notes` | free text |

Up to 100 lines per order. A line is one of:

- **Asset model** - an asset model id;
- **Cable type** - a cable type id and length in millimetres.

Each line has a quantity (1 to 1,000,000), an optional unit cost in minor units and a `receivedQuantity` starting at 0. The form can add and remove lines.

## Receiving lines

On the order page, each line has a receive form: enter a whole quantity no greater than the line's outstanding quantity. Receiving records the quantity and updates the order status:

- all lines received -> **Received**;
- partial receipt -> **Part Received**;
- a cancelled order cannot be received.

The receive response redirects to the pre-filled intake form:

- **Asset model line** -> `/assets/new?modelId=...&supplier=...&purchaseDate=...&notes=...` so a serialised asset can be created for the model with supplier and purchase date filled.
- **Cable length line** -> `/cables/batches/new?cableTypeId=...&length=...&lengthUnit=...&quantity=...&supplier=...&supplierId=...&purchaseOrderId=...&poReference=...&orderDate=...&unitCost=...&notes=...` so a cable batch can be created with the supplier, PO reference, date, cost and notes filled.

Saving the cable batch stores the supplier and purchase order links on the batch; the batch page shows the linked purchase order number. The free-text supplier and PO reference columns stay filled so lists and exports keep working. Saving the asset intake records the supplier name and purchase date on the asset.

## PDF

`GET /purchase-orders/:id/pdf` renders a branded purchase order PDF from the database branding of the receiving company, listing details, lines, quantities, received counts, costs and a received-by signature line.

## Roles

`admin` all; Manager read and write; Warehouse and Read-only read; Crew none.

## Limits

- Purchase orders are operational records: no payments, no supplier invoice matching, no accounting.
- Receiving a line opens an intake form; the order's received count does not confirm that the intake form was saved. Use the linked batch or asset page to confirm.
- No CSV export or list report for orders yet; the PDF is per order.

# Invoices

Hire invoices are lightweight operational records linked to a dry-hire booking. They are **not accounting**: there is no ledger, payment processing, tax engine or multi-currency conversion. Viewing needs `invoices.read`; creating, editing, marking paid and pre-filling need `invoices.write`.

## Creating an invoice

- From a dry-hire booking page, **New invoice** (`/invoices/new?bookingId=<id>`) prefills the customer, booking link and lines from the booking's requested items (unit prices start at 0.00). A booking that is not dry hire is refused.
- From **Commercial -> Invoices** (`/invoices`), **New invoice** opens a blank form.

An invoice stores:

| Field | Meaning |
|-------|---------|
| `invoiceNumber` | unique case-insensitively |
| `bookingId` | optional; must be a dry-hire booking when linked |
| `customerCompanyId` | customer company on the invoice |
| `companyId` | issuing company; its branding is used on the PDF |
| `issueDate` | date |
| `dueDate` | optional |
| `taxRate` | percentage up to two decimals (0-100), stored as basis points |
| `notes` | free text |
| `status` | Draft, Issued, Paid or Void |

Lines hold a description, whole quantity (1 to 1,000,000) and unit price in minor units (up to two decimals). The form can add and remove lines.

## Totals

Totals are computed when the invoice is read:

```
subtotal = sum(quantity x unit price)
tax      = round(subtotal x tax_rate_bps / 10000)
total    = subtotal + tax
```

One tax rate applies per invoice (the form allows one rate); zero means no tax. Amounts are stored and shown in minor units with two decimals.

## Statuses and paid

A new invoice starts in **Draft**; change it to **Issued** when sent. **Mark paid** (`POST /invoices/:id/paid`) sets the status to **Paid** manually. A **Void** invoice cannot be marked paid. Status is a manual record; there is no payment tracking.

## PDF

`GET /invoices/:id/pdf` renders a branded invoice with the **issuing company's** branding from the database - the name, contacts and logo from `BrandingResolver.brandingFor(invoice.companyId)`, not a hardcoded company. The PDF uses the shared letterhead/table layout and lists invoice details, lines, subtotal, tax rate, tax, total and notes. Missing logos fall back to text letterhead.

## Navigation

The **Commercial** category appears when an account holds `invoices.read` or `purchasing.read`, and groups Invoices, Purchase orders and Suppliers.

## Roles

- `admin` - all permissions.
- Manager - read and write.
- Warehouse, Read-only - read.
- Crew - none.

A Read-only account can view invoices and download PDFs, but cannot create or change them.

## Limits

- Allocated tax rate is per invoice, not per line.
- No credit notes, recurring invoices or payment reminders.
- No CSV export or list report for invoices yet; the PDF is per invoice.

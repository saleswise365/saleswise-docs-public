---
title: Add and manage vendors
description: Create a vendor record and review its linked items and payments.
---

# Add and manage vendors

Vendors are used by inventory workflows such as stock orders and damaged goods records. Create the vendor in the same shop where you plan to use it.

## Add a vendor

1. Open **Administration → Inventory → Vendors**.
2. Select **Add Vendor**.
3. On **General**, enter the vendor details. The form requires a full name, phone number, company name, and account number. Enter a valid email as well: **Save** stays unavailable with an empty email even though the field is not marked as required. Notes are optional.
4. Select **Save**. After saving, reopen the vendor from the list to confirm the details.

![The Add vendor form with synthetic values in the General tab](/images/tenant/inventory/vendor-add-form-en.jpg)

*Required fields are marked with an asterisk. The balance is read-only and is calculated from stock orders and payments.*

In 2026-11-15 English and 2026-11-26 Arabic development tests, synthetic vendors were saved after the required fields and a valid email were entered; the Arabic test vendor was deleted afterward through the bulk-delete confirmation and no longer appeared in the list. If **Save** stays unavailable, check the email field first, then the remaining fields.

## Review or edit a vendor

Open a vendor from the list to review its saved details. After a vendor is saved, the form also shows **Items** and **Payments** tabs for linked records. In a 2026-11-26 development test, changing a saved vendor and selecting **Save** returned an HTTP 500 error and the change was not stored. Reopen the vendor after any edit to confirm what was actually saved; do not assume an edit succeeded from the dialog closing.

## Before deleting a vendor

Deleting a vendor may be blocked when it has linked records, such as items, payments, stock orders, or damaged goods records. If deletion is blocked, review the linked records before trying again.

[Create and receive a stock order](/en/docs/tenant/inventory/stock-orders) · [Inventory overview](/en/docs/tenant/inventory)

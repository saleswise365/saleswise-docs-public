---
title: Record damaged goods and reduce stock
description: Save a damaged goods record, submit it, and approve the stock deduction.
---

# Record damaged goods and reduce stock

Check the product's available stock in **Product List** before recording damage. Use the same shop throughout. Approval removes the recorded quantity from stock; saving or submitting the record alone does not.

1. Open **Administration → Inventory → Damaged Goods** and select **+ Damaged Goods Record**.
2. On **General**, confirm the shop and choose the supplier. In the tested form, saving without a supplier failed even though the field was not marked as required.
3. On **Items**, select **Add Products**. Search for an in-stock product, select it, and set the damaged quantity, reason, disposition method, and any useful notes. Select **Add to Damaged Goods**.
4. Review the item row and select **Save**. Reopen the record to confirm it was saved as a draft.
5. Select **Submit for Approval**. Check the product stock: submission alone should leave it unchanged.
6. When authorized to approve the record, select **Approve**. Reopen **Product List** and confirm that the stock decreased by the approved quantity.

In a 2026-11-26 English development test, a synthetic draft with one item was saved, submitted without a stock change, then approved; stock fell from 1 to 0. In the Arabic form checked on 2026-11-26, **Save** stayed unavailable while the **Items** tab had no rows, and the supplier field was not marked as required. If **Save** reports an error with no supplier selected, choose the supplier and retry. If the stock count does not update immediately, refresh the list before taking another action.

[Create and receive a stock order](/en/docs/tenant/inventory/stock-orders) · [Inventory overview](/en/docs/tenant/inventory)

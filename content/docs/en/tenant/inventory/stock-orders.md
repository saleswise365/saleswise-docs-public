---
title: Create and receive a stock order
description: Select a supplier and product, save a stock order, and receive its units.
---

# Create and receive a stock order

Add the product first and make sure it belongs to the selected shop. In **Product List**, note its current stock. You also need a supplier available for selection.

## Create the order

1. Open **Administration → Inventory → Stock Orders** and select **+ Stock Order**.
2. On **General**, choose the supplier and check the shop and order date. Add an expected delivery date or notes if useful.
3. On **Items**, select **Add Products**. Search for the product, select it, set the quantity and unit cost, then select **Add to Stock Order**.
4. Review the item row and total. Select **Save**, then reopen the order to confirm its details.

![The Items tab of a new stock order with one synthetic product row](/images/tenant/inventory/stock-order-items-en.jpg)

*The Items tab after adding a product: quantity, unit cost, and total appear per row. The screenshot shows the English interface; the Arabic interface has the same layout, mirrored.*

## Receive the units

1. In the saved order, select **Mark as Ordered**. The product stock should remain unchanged at this stage.
2. When the units have arrived, select **Mark as Fully Received**.
3. Reopen **Product List** in the same shop and check that the product stock has increased by the received quantity.

![A synthetic stock order with Received selected in the status steps](/images/tenant/inventory/stock-order-received-en.jpg)

*The status steps after receiving a synthetic stock order.*

In a 2026-12-01 Arabic development test with a synthetic product, one ordered unit was saved as a draft, marked as ordered, and received once: stock went from 2 to 3, and no further receive action was offered on the received order. In a 2026-11-26 English development test, a synthetic draft with one item was saved and reopened; one ordered unit kept stock at 0, and one receipt raised it to 1. If a supplier or product is unavailable, check the selected shop and your workspace access before saving. In the Arabic form checked on 2026-11-26, **Add Products** became available after a supplier was selected, while **Save** stayed unavailable until an item was added.

Do not repeat the receipt action to troubleshoot a delayed result; refresh the product and order first. In a 2026-11-25 development test with an isolated synthetic order, receiving the same order again allowed stock to increase twice and the test data was corrected afterward; this fix is still required. Do not repeat receipt on the same order.

To record stock that can no longer be used, see [damaged goods](/en/docs/tenant/inventory/damaged-goods). [Inventory overview](/en/docs/tenant/inventory).

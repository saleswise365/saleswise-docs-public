---
title: Prepare estimate items in Warehouse
description: Use Warehouse to select products and prepare estimate items; it does not adjust stock directly.
---

# Prepare estimate items in Warehouse

Warehouse helps you collect products from the selected shop and prepare them for an estimate. It is a preparation workspace, not a direct stock adjustment screen. Receiving stock happens through [stock orders](/en/docs/tenant/inventory/stock-orders), and stock deductions after damage happen through [damaged goods approval](/en/docs/tenant/inventory/damaged-goods).

## Before you start

- Open the shop that contains the products you want to work with.
- Confirm the products exist in [Product List](/en/docs/tenant/catalog/products).
- Use an authorized account with access to Warehouse.

## Prepare items

1. Open **Administration → Inventory → Warehouse**.
2. Browse the catalog, search for products, or scan a barcode if your device and workflow support it.
3. Select a product. If the product has variants, choose the variant before adding it.
4. Review the selected items in the estimate area. Adjust quantities or remove items as needed before creating the estimate.
5. When ready, select **Create Estimate**. The estimate details are completed in the estimate form that opens from Warehouse.

## Optional actions

- **Print or preview:** Use the print options to review the selected items before sharing or printing.
- **Export CSV:** Export the selected items when you need a local copy of the current estimate list.
- **Favorites:** Mark frequently used products as favorites to find them faster.

## Important limits

- Warehouse does not directly increase or decrease product stock. Use stock orders for incoming stock and damaged goods for approved deductions.
- If you are offline, available catalog data, saved estimates, and sync behavior depend on what was prepared earlier on the device and your workspace configuration. Do not assume an unsynced estimate has been delivered.
- Available actions and visible labels can vary by workspace configuration, language, and account access.

[Inventory overview](/en/docs/tenant/inventory) · [Create and receive a stock order](/en/docs/tenant/inventory/stock-orders)
# Shopify for Test Developers

This guide is for test developers who are new to Shopify.

## What Shopify is

- Shopify is an ecommerce platform that powers the storefront and checkout.
- In this project, Shopify is the primary UI for Haiven POS.
- The backend will connect to Shopify using APIs and app integration.

## Key concepts

- **Storefront**: The customer-facing website or POS interface.
- **Products**: Items sold through the Shopify catalog.
- **Orders**: Transactions created from checkout flows.
- **Apps**: Extensions that add functionality to Shopify stores.

## What you should test first

1. **User flows**
   - Add items to cart.
   - Complete checkout.
   - View orders and receipts.
2. **Shopify integration points**
   - API responses from the backend.
   - Data synchronization between Shopify and the POS.
3. **Error handling**
   - Missing product data.
   - Payment failures.
   - Inventory mismatches.

## Working with the team

- Ask the backend and frontend members for API expectations.
- Use acceptance criteria that describe real merchant behavior.
- Capture Shopify-specific assumptions in this file.

## Tips for prompt-driven AI testing

- Give AI the flow, expected result, and error conditions.
- Example prompt:
  - "Write test cases for a Shopify checkout flow where the customer adds 3 items, applies a discount code, and completes payment."

# MotoFix Orders

## Purpose

The Orders system handles customer purchases from cart checkout until order completion.

## Main Data

An order may contain:

- Order ID
- Customer ID
- Customer information
- Products
- Quantity
- Price
- Total amount
- Delivery address
- Payment method
- Order status
- Order date

## Order Flow

Customer
→ Add products to cart
→ Checkout
→ Create order
→ Save order data
→ Save order items
→ Clear cart
→ Admin receives order
→ Admin updates order status
→ Customer sees updated status

## Common Order Statuses

- Pending
- Processing
- Shipped
- Delivered
- Cancelled

## Backend

Order API routes are handled by the MotoFix Express backend.

Main API area:

`/api/orders`

## n8n Integration

MotoFix can send new-order information to n8n.

Expected order information may include:

- order_id
- customer_id
- customer_email
- total
- status
- items

## Important Rules

Before changing order functionality:

1. Inspect the existing order route.
2. Check the cart logic.
3. Check the order_items logic.
4. Preserve existing order status behavior.
5. Do not accidentally create duplicate orders.
6. Do not clear the cart before the order is successfully created.
7. Test checkout after making changes.

## Current Goal

Make the order system work correctly with the online MotoFix backend and Firebase database.

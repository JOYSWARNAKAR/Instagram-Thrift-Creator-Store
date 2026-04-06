# Instagram Thrift Creator Store Database

## Overview

This repository contains the Entity-Relationship (ER) diagram for the database design of a small Instagram-based thrift store. The store sells thrifted fashion items and handmade products, managing inventory, customer orders, payments, and shipping.

## Business Context

A small creator has started an Instagram-based store selling thrifted fashion items and handmade products. Initially, orders were handled through Instagram DMs and WhatsApp. As the business grows, there's a need to:

- Better manage products and stock
- Track customer orders properly
- Maintain delivery and payment information

Key considerations:
- Thrifited items are often unique (one piece available)
- Handmade items can have multiple units
- Items may have details like size, color, or condition
- Store customer details, order history, payment status, and shipping status

## Database Schema

The ER diagram (`ER diagram for small business structure.png`) illustrates the following main entities and relationships:

### Entities

- **Products**: Represents both thrifted and handmade items
  - Attributes: Product ID, Name, Type (Thrifted/Handmade), Description, Price, Stock Quantity, Size, Color, Condition
- **Customers**: Information about buyers
  - Attributes: Customer ID, Name, Contact Info (Instagram handle, WhatsApp, etc.)
- **Orders**: Customer purchases
  - Attributes: Order ID, Customer ID, Order Date, Total Amount
- **Order Items**: Details of items in each order
  - Attributes: Order Item ID, Order ID, Product ID, Quantity, Price
- **Payments**: Payment records for orders
  - Attributes: Payment ID, Order ID, Amount, Status, Payment Method
- **Shipments**: Delivery information
  - Attributes: Shipment ID, Order ID, Shipping Address, Status, Tracking Number

### Relationships

- A Customer can have multiple Orders (1:N)
- An Order contains multiple Order Items (1:N)
- An Order Item references a Product (N:1)
- An Order has one Payment (1:1)
- An Order has one Shipment (1:1)

## Usage

This ER diagram serves as the foundation for implementing the database. Use it to create tables in a relational database system like MySQL, PostgreSQL, or SQLite.

## Contributing

If you have suggestions for improving the database design, please open an issue or submit a pull request.

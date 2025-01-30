# Database Schema

This document provides an overview of the database schema for the system, including tables, fields, and relationships.


## Schema Diagram



![FISchema drawio (1)](https://github.com/user-attachments/assets/c5d7f775-4247-4d58-99d3-9a30af284ac7)
<p align="center">Fig 1: Schema Diagram for E-Commerce Platform</p>

The diagram represents the database schema for an e-commerce system, illustrating key entities such as Users, Products, Orders, and Carts. It defines the relationships between these entities, ensuring efficient data management for handling user interactions, product inventory, and order processing.

## Tables and Fields

### 1. **User**
Stores user details, including roles and statuses.

| Field         | Type       | Description                          |
|--------------|-----------|--------------------------------------|
| `id`         | INT (PK)   | Unique identifier for the user       |
| `name`       | VARCHAR    | Full name of the user               |
| `email`      | VARCHAR    | Email address                        |
| `phone`      | VARCHAR    | Contact number                      |
| `gender`     | ENUM       | Gender of the user                  |
| `role`       | ENUM       | Role type (e.g., Admin, Customer)   |
| `isActive`   | BOOLEAN    | Status of the user                  |
| `CreatedBy`  | INT (FK)   | ID of the creator                   |
| `CreatedDate` | TIMESTAMP | Timestamp of creation               |
| `updatedBy`  | INT (FK)   | ID of the last updater              |
| `updatedDate` | TIMESTAMP | Timestamp of last update            |

---

### 2. **Address**
Stores user addresses for shipping and billing purposes.

| Field         | Type       | Description                           |
|--------------|-----------|---------------------------------------|
| `id`         | INT (PK)   | Unique identifier for the address     |
| `userId`     | INT (FK)   | Foreign key referencing the User table |
| `streetAddress` | VARCHAR | Street address details                |
| `city`       | VARCHAR    | City name                              |
| `state`      | VARCHAR    | State name                             |
| `country`    | VARCHAR    | Country name                           |
| `zip`        | VARCHAR    | Postal code                           |
| `type`       | ENUM       | Address type (e.g., Billing, Shipping) |
| `isActive`   | BOOLEAN    | Status of the address                 |
| `CreatedBy`  | INT (FK)   | ID of the creator                     |
| `CreatedDate` | TIMESTAMP | Timestamp of creation                 |
| `updatedBy`  | INT (FK)   | ID of the last updater                |
| `updatedDate` | TIMESTAMP | Timestamp of last update              |

---

### 3. **Product**
Stores product details, including categories and stock availability.

| Field         | Type       | Description                           |
|--------------|-----------|---------------------------------------|
| `id`         | INT (PK)   | Unique identifier for the product     |
| `name`       | VARCHAR    | Product name                          |
| `imageUrl`   | VARCHAR    | URL of the product image              |
| `price`      | DECIMAL    | Price of the product                  |
| `unitOfMeasurementId` | INT (FK) | Foreign key referencing UnitOfMeasurement |
| `CategoryId` | INT (FK)   | Foreign key referencing Category      |
| `stockQuantity` | INT     | Quantity in stock                     |
| `discountAmount` | DECIMAL | Discount amount applicable           |
| `isActive`   | BOOLEAN    | Status of the product                 |
| `CreatedBy`  | INT (FK)   | ID of the creator                     |
| `CreatedDate` | TIMESTAMP | Timestamp of creation                 |
| `updatedBy`  | INT (FK)   | ID of the last updater                |
| `updatedDate` | TIMESTAMP | Timestamp of last update              |

---

### 4. **Category**
Defines product categories.

| Field         | Type       | Description                    |
|--------------|-----------|--------------------------------|
| `id`        | INT (PK)  | Unique identifier for category |
| `name`      | VARCHAR   | Category name                  |
| `isActive`  | BOOLEAN   | Status of the category         |
| `CreatedBy` | INT (FK)  | ID of the creator              |
| `CreatedDate` | TIMESTAMP | Timestamp of creation        |
| `updatedBy` | INT (FK)  | ID of the last updater         |
| `updatedDate` | TIMESTAMP | Timestamp of last update      |

---

### 5. **UnitOfMeasurement (UOM)**
Defines units for measuring products.

| Field        | Type      | Description                    |
|-------------|----------|--------------------------------|
| `id`       | INT (PK) | Unique identifier for the unit  |
| `name`     | VARCHAR  | Unit name (e.g., kg, liter)     |
| `value`    | VARCHAR  | Unit value                      |
| `isActive` | BOOLEAN  | Status of the unit             |
| `CreatedBy` | INT (FK) | ID of the creator              |
| `CreatedDate` | TIMESTAMP | Timestamp of creation      |
| `updatedBy` | INT (FK) | ID of the last updater         |
| `updatedDate` | TIMESTAMP | Timestamp of last update    |

---

### 6. **OrderProduct**
Stores product details within an order.

| Field         | Type       | Description                              |
|--------------|-----------|------------------------------------------|
| `id`         | INT (PK)  | Unique identifier for the mapping         |
| `productId`  | INT (FK)  | Foreign key referencing Product table     |
| `orderId`    | INT (FK)  | Foreign key referencing Order table       |
| `quantity`   | INT       | Quantity of product in the order         |
| `price`      | DECIMAL   | Price of the product                     |
| `discountAmount` | DECIMAL | Discount amount applied             |
| `totalPrice` | DECIMAL   | Total price after discount              |
| `isActive`   | BOOLEAN   | Status of the mapping                    |
| `CreatedBy`  | INT (FK)  | ID of the creator                        |
| `CreatedDate` | TIMESTAMP | Timestamp of creation               |
| `updatedBy`  | INT (FK)  | ID of the last updater                   |
| `updatedDate` | TIMESTAMP | Timestamp of last update             |

---

### 7. **Order**
Stores order details, including total price and order status.

| Field         | Type       | Description                            |
|--------------|-----------|----------------------------------------|
| `id`        | INT (PK)  | Unique identifier for the order         |
| `userId`    | INT (FK)  | Foreign key referencing User table      |
| `stageId`   | INT       | Current stage of the order              |
| `totalAmount` | DECIMAL  | Total amount of the order              |
| `ShippingAmount` | DECIMAL | Shipping charges                    |
| `isActive`  | BOOLEAN   | Status of the order                    |
| `CreatedBy` | INT (FK)  | ID of the creator                      |
| `CreatedDate` | TIMESTAMP | Timestamp of creation               |
| `updatedBy` | INT (FK)  | ID of the last updater                 |
| `updatedDate` | TIMESTAMP | Timestamp of last update             |

---

### 8. **Cart**
Stores cart details for each user.

| Field         | Type      | Description                          |
|--------------|----------|--------------------------------------|
| `id`        | INT (PK) | Unique identifier for the cart      |
| `userId`    | INT (FK) | Foreign key referencing User table  |
| `productId` | INT (FK) | Foreign key referencing Product table |
| `quantity`  | INT      | Quantity of the product in the cart |
| `totalPrice` | DECIMAL | Total price for the cart items     |
| `discountAmount` | DECIMAL | Discount applied               |
| `isActive`  | BOOLEAN  | Status of the cart                  |
| `CreatedBy` | INT (FK) | ID of the creator                   |
| `CreatedDate` | TIMESTAMP | Timestamp of creation            |
| `updatedBy` | INT (FK) | ID of the last updater              |
| `updatedDate` | TIMESTAMP | Timestamp of last update         |

---


### Thank you for Reading our database design wiki ☺️





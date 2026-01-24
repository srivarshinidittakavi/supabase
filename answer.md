# Database Relationships

## Definition of a Database Relationship

A **database relationship** defines how two or more tables are logically connected to each other using keys (primarily **primary keys** and **foreign keys**). Relationships help maintain **data integrity**, **reduce redundancy**, and enable meaningful data retrieval across multiple tables.

In relational databases, relationships describe how data in one table relates to data in another table.

---

## Types of Database Relationships

There are three main types of database relationships:

1. One-to-One (1:1)
2. One-to-Many (1:N)
3. Many-to-Many (M:N)

Each of these is commonly used in real-world applications such as **e-commerce systems**.

---

## 1. One-to-One Relationship (1:1)

### Explanation

In a **one-to-one relationship**, one record in Table A is associated with **exactly one** record in Table B, and vice versa.

This type of relationship is used when data is logically separated for security, performance, or modular design reasons.

### E-commerce Example

**Users ↔ User Profiles**

* Each user has exactly one profile
* Each profile belongs to exactly one user

### Example Tables

* `users(user_id, email, password)`
* `user_profiles(profile_id, user_id, address, phone)`

Here, `user_profiles.user_id` is a **foreign key** referencing `users.user_id`.

### Diagram

```
Users
+---------+
| user_id |
+---------+
     |
     |
     v
User_Profiles
+------------+
| profile_id |
| user_id    |
+------------+
```

---

## 2. One-to-Many Relationship (1:N)

### Explanation

In a **one-to-many relationship**, one record in Table A can be related to **multiple records** in Table B, but each record in Table B is related to only one record in Table A.

This is the **most common** type of relationship in databases.

### E-commerce Example

**Customers ↔ Orders**

* One customer can place many orders
* Each order belongs to only one customer

### Example Tables

* `customers(customer_id, name, email)`
* `orders(order_id, customer_id, order_date, total_amount)`

Here, `orders.customer_id` is a **foreign key** referencing `customers.customer_id`.

### Diagram

```
Customers
+-------------+
| customer_id |
+-------------+
      |
      | 1
      |
      | N
      v
Orders
+-----------+
| order_id  |
| customer_id|
+-----------+
```

---

## 3. Many-to-Many Relationship (M:N)

### Explanation

In a **many-to-many relationship**, multiple records in Table A can be related to multiple records in Table B.

Relational databases **cannot directly implement** M:N relationships, so a **junction (bridge) table** is used.

### E-commerce Example

**Orders ↔ Products**

* One order can contain many products
* One product can appear in many orders

### Example Tables

* `orders(order_id, customer_id, order_date)`
* `products(product_id, name, price)`
* `order_items(order_id, product_id, quantity)`

`order_items` acts as the **junction table** and contains foreign keys referencing both `orders` and `products`.

### Diagram

```
Orders        Order_Items        Products
+---------+   +-------------+   +-----------+
| order_id|-->| order_id    |<--| product_id|
+---------+   | product_id  |   +-----------+
              | quantity    |
              +-------------+
```

---

## Summary

| Relationship Type | Description                                                | E-commerce Example |
| ----------------- | ---------------------------------------------------------- | ------------------ |
| One-to-One        | One record linked to one record                            | User ↔ Profile     |
| One-to-Many       | One record linked to many records                          | Customer ↔ Orders  |
| Many-to-Many      | Many records linked to many records using a junction table | Orders ↔ Products  |

---

## Conclusion

Database relationships are fundamental to designing scalable and efficient databases. In an e-commerce application, proper use of relationships ensures accurate order tracking, customer management, and product handling while maintaining data integrity and normalization.

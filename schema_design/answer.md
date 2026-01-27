# Schema Design Fundamentals – Theory

## What schema design is and what a database schema represents

Schema design is the process of planning how data will be organized, stored, and related inside a relational database. A database schema is the blueprint of the database. It defines tables, columns, data types, relationships between tables, and constraints. The schema does not store actual data; instead, it describes the structure and rules that the data must follow. For example, a schema may define a `users` table and an `orders` table and specify how they are connected using a foreign key.

## Why schema design is required before writing backend code

Schema design is required before writing backend code because backend logic depends entirely on how data is stored and accessed. If the structure of tables, relationships, and constraints is unclear, backend APIs become confusing, error-prone, and inefficient. A well-designed schema allows backend developers to write clean queries, enforce rules at the database level, and avoid repeated validations in code. Designing the schema first ensures that the backend interacts with a stable and reliable data model.

## How poor schema design impacts data consistency, maintenance, and scalability

Poor schema design can lead to inconsistent data, such as duplicate records or missing values. For example, storing the same user email in multiple tables increases the chance of mismatches. Maintenance becomes difficult because small changes require updates in many places. Scalability is also affected, as poorly structured tables lead to slow queries, complex joins, and performance issues when data grows. Over time, fixing a bad schema becomes costly and risky.

## What validations are in schema design and why databases enforce them

Validations in schema design are rules applied at the database level to ensure data correctness and integrity. Common validations include NOT NULL to prevent missing values, UNIQUE to avoid duplicate data, DEFAULT to assign automatic values, and PRIMARY KEY to uniquely identify records. Databases enforce these validations to guarantee that invalid or inconsistent data cannot be inserted, even if backend code fails or multiple applications access the same database.

## The difference between a database schema and a database table

A database schema is the overall structure or logical container that defines how the database is organized. A database table is a single component within the schema that stores data in rows and columns. In simple terms, the schema is the design plan, while tables are the actual structures that hold data according to that plan.

## Why a table should represent only one entity

Each table should represent only one entity to keep data clear, consistent, and easy to manage. An entity is a real-world object such as a user, product, or order. Mixing multiple entities in one table leads to repeated columns, empty fields, and confusion. For example, combining user and order data in one table would cause duplication and make updates difficult.

## Why redundant or derived data should be avoided in table design

Redundant data is data that is stored multiple times, and derived data is data that can be calculated from existing values. Both should be avoided because they increase the risk of inconsistency. For example, storing both `date_of_birth` and `age` is problematic because age changes over time. If derived data is needed, it should be calculated during queries instead of being stored.

## The importance of choosing correct data types while designing tables

Choosing correct data types is important for accuracy, performance, and storage efficiency. Using appropriate types ensures valid data is stored and queries run faster. For example, using INTEGER for numeric values, DATE or TIMESTAMP for time-related data, and BOOLEAN for true/false values makes the database more reliable. Incorrect data types can lead to validation issues, wasted storage, and complex query logic.

## Conclusion

Schema design is the foundation of a reliable relational database. A well-designed schema improves data integrity, simplifies backend development, and ensures the system can scale and evolve over time. By carefully defining entities, relationships, constraints, and data types, developers can build databases that are efficient, maintainable, and robust.

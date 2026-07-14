# Week 2 - Entity and Relationship Analysis

## Project Title
**E-Commerce Order Management Database System**

## Overview
This folder contains the Week 2 deliverables for the **E-Commerce Order Management Database System** project. The purpose of this phase is to identify the database entities, define their attributes, establish primary and foreign keys, analyze relationships between entities, and determine the cardinality of each relationship.

The analysis is based on the Software Requirement Specification (SRS) prepared in Week 1.

---

## Objectives

- Identify all entities required for the system.
- Define attributes for each entity.
- Identify Primary Keys (PK).
- Identify Foreign Keys (FK).
- Apply database constraints:
  - NOT NULL
  - UNIQUE
  - CHECK
  - DEFAULT
- Analyze relationships between entities.
- Determine relationship cardinality.
- Prepare Entity and Relationship Analysis documentation.

---

## Folder Structure

```text
Week2/
│── Entity_Analysis_Report.pdf
│── Entity_Relationship_Analysis.pdf
│── README.md
```

---

## Files Description

### 1. Entity_Analysis_Report.pdf

This report contains:

- Introduction
- Project Overview
- Entity Identification
- Entity Description
- Entity Attributes
- Primary Keys
- Foreign Keys
- Database Constraints
- Summary

The report covers the following entities:

- Customer
- Product
- Category
- Order
- OrderItem
- Payment
- Shipment
- Cart
- CartItem
- Admin

---

### 2. Entity_Relationship_Analysis.pdf

This report contains:

- Introduction
- Relationship Analysis
- Relationship Types
- Business Rules
- Cardinality Analysis
- Relationship Summary
- Conclusion

Relationships analyzed include:

- Customer → Order
- Category → Product
- Order → OrderItem
- Product → OrderItem
- Order → Payment
- Order → Shipment
- Customer → Cart
- Cart → CartItem
- Product → CartItem
- Order ↔ Product (Many-to-Many using OrderItem)

---

## Database Constraints Used

### Primary Key (PK)

Uniquely identifies each record in a table.

### Foreign Key (FK)

Maintains relationships between tables.

### NOT NULL

Ensures that mandatory fields cannot store NULL values.

### UNIQUE

Ensures duplicate values are not allowed.

### CHECK

Validates data based on specified conditions.

### DEFAULT

Assigns a default value when no value is provided.

---

## Relationship Cardinality

| Relationship | Cardinality |
|--------------|------------|
| Customer → Order | One-to-Many (1:M) |
| Category → Product | One-to-Many (1:M) |
| Order → OrderItem | One-to-Many (1:M) |
| Product → OrderItem | One-to-Many (1:M) |
| Order → Payment | One-to-One (1:1) |
| Order → Shipment | One-to-One (1:1) |
| Customer → Cart | One-to-One (1:1) |
| Cart → CartItem | One-to-Many (1:M) |
| Product → CartItem | One-to-Many (1:M) |
| Order ↔ Product | Many-to-Many (M:N) |

---

## Technologies Used

- Database Management System (DBMS)
- Entity Relationship Modeling (ER Model)
- Microsoft Word
- PDF Documentation
- Git & GitHub

---

## Learning Outcomes

After completing this activity, the following concepts were understood:

- Entity Identification
- Attribute Analysis
- Primary Key Design
- Foreign Key Relationships
- Database Constraints
- Relationship Mapping
- Cardinality Analysis
- Database Normalization Basics

---

## Author

**Name:** S. Tharun Sasi

**Course:** Bachelor of Computer Applications (BCA)

**Project:** E-Commerce Order Management Database System

**Week:** Week 2 – Entity and Relationship Analysis

---

## License

This project is developed for educational purposes as part of the Database Management System (DBMS) coursework.

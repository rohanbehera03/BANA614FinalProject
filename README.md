# Chili's Dine-In Order & Payment Database

**BANA 614 | Fall 2026 | Group Database Development Project**

A Microsoft Access relational database project designed around dine-in order and payment management at **Chili's Grill & Bar, Northridge, California**. The project connects customers, employees, dining tables, menu items, orders, order lines, and payments in a structured data model and uses SQL queries to support management reporting.

> **Project context:** Academic case study focused on the Chili's location at 9200 Reseda Boulevard, Northridge. This is not presented as an official Chili's production system.

## Problem & Goals

Dine-in transactions involve multiple related records: a customer, the employee serving the order, a dining table, individual purchased items, and one or more payments. Keeping this information connected reduces duplication and allows restaurant managers to review business activity without manually reconciling separate records.

**Objectives**
- Design a centralized relational database for dine-in transactions.
- Define entities, keys, and business rules for referential integrity.
- Normalize the relational model through **Third Normal Form (3NF)**.
- Support multi-item orders and multiple payments on a single order, including split checks.
- Develop **seven Microsoft Access SQL queries** for operational and analytical reporting.

## Technology & Methods

- **Microsoft Access:** relational database implementation and SQL queries
- **Entity-Relationship Diagram (ERD):** relationships and cardinality constraints
- **Relational modeling:** primary keys, foreign keys, and normalization to 3NF
- **SQL:** multi-table joins, self-joins, `GROUP BY`, `HAVING`, and correlated and non-correlated subqueries

## Database Design

The database contains **eight tables**:

| Table | Purpose | Primary key |
| --- | --- | --- |
| `CUSTOMER` | Customer names and contact information | `CustomerID` |
| `EMPLOYEE` | Staff roles and supervisor relationships | `EmployeeID` |
| `DINING_TABLE` | Dining tables and seating capacity | `TableID` |
| `MENU_CATEGORY` | Menu classifications | `CategoryID` |
| `MENU_ITEM` | Menu items and standard prices | `MenuItemID` |
| `RESTAURANT_ORDER` | Order date, status, customer, employee, and table | `OrderID` |
| `ORDER_LINE` | Items purchased, quantities, and unit prices | `OrderLineID` |
| `PAYMENT` | Payment date, amount, and method | `PaymentID` |

**Key relationship rules**
- A customer can have many orders; each order is assigned to one customer in the final model.
- Each order is processed by one employee and assigned to one dining table.
- Each menu item belongs to one menu category.
- Each order contains one or more order lines; each line references one menu item.
- Each completed order is associated with at least one payment, and multiple payments can be associated with one order.
- Employees may have a supervisor, modeled by the `EMPLOYEE.SupervisorID` self-reference.

The final report includes the full ERD, relational schema, business-rule justifications, and the 1NF-to-3NF normalization discussion.

## SQL Queries & Business Questions

| # | SQL technique | Business question answered |
| --- | --- | --- |
| 1 | Multi-table `INNER JOIN` | Which menu items did customers order, and on what dates? |
| 2 | `GROUP BY` and `SUM` | What is the total recorded payment amount by payment method? |
| 3 | Non-correlated subquery | Which menu items are priced above the average menu price? |
| 4 | Joins and correlated subquery | Which customer payments exceed the average for their payment method? |
| 5 | Self-join | Which employees report to which supervisors? |
| 6 | Join, `GROUP BY`, and `HAVING` | Which employees processed more than one order, and how many? |
| 7 | Join, `GROUP BY`, and non-correlated subquery | What are payment-method totals for payments above the overall average amount? |

The project report provides each query's description, Access SQL code, and output screenshot.

## Illustrative Query Results

The following figures are shown in the final report's query-output screenshots. They reflect the project's database records, **not verified real-world revenue for Chili's**.

**Recorded payment totals by method (Query 2):**

| Payment method | Total |
| --- | ---: |
| Credit Card | $1,516.43 |
| Cash | $832.37 |
| Debit Card | $440.85 |
| Gift Card | $418.96 |

**Management takeaways:** The database supports reviews of payment-method distribution, order-processing volume by employee, menu-price comparisons, and supervisor reporting relationships. These are analytical capabilities demonstrated by the queries, not claims of operational improvement at the restaurant.

## Source Materials & Deliverables

Requirements were informed by a Chili's menu and an example customer receipt, reproduced in the report appendix. The attached coursework documents are:

- `BANA614GroupProject-2026 (1).docx` - assignment requirements
- `BANA614 Group Project Milestone Report.pdf` - initial ERD, business rules, project schedule, and responsibilities
- `BANA614_GroupProject_Report_Chillis.pdf` - final requirements, design, SQL queries, outputs, and appendix

**Microsoft Access database file:** The assignment calls for a functioning Access application, but an `.accdb` file was not included among the materials provided here. Add it to the repository if it is available.

## How to Explore the Project

1. Open the final report to review the business requirements, ERD, and normalization rationale.
2. Review the seven query descriptions, SQL statements, and output screenshots in the report.
3. If the `.accdb` database file is added, open it with a compatible Microsoft Access installation to inspect tables, relationships, and saved queries.

> File names and database-opening steps can be updated after the actual Access application is added to this repository.

## Scope & Future Improvements

**In scope:** Dine-in customers, employees, tables, menu categories and items, restaurant orders, order lines, payments, and management-reporting queries.

**Out of scope:** Reservations, inventory, employee scheduling, delivery orders, and customer loyalty programs. These are potential extensions rather than implemented features.

Potential improvements discussed in the report include consistent data-entry practices, routine data-quality checks, regular reporting, and assigning responsibility for maintaining accurate records.

## Team

| Contributor | Project responsibility |
| --- | --- |
| Abylay Berlibekov | Access development |
| Arsen Shakhbazyan | Project management |
| Brandon Murray | Business liaison |
| Juan Saavedra | Report editing |
| Nicole Suryadi | Data modeling |
| Rohan Behera | SQL query development |

## Notes

Prepared as a **BANA 614 group project (Fall 2026)**. The README summarizes the accompanying milestone and final reports. Screenshots and sample data are documented in the final report; consult that report for the complete SQL statements, schema diagrams, and assumptions.

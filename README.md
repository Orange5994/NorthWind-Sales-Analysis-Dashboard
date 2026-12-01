# 1. Northwind Sales Analysis Dashboard

A Power BI dashboard on the classic Northwind trading database: a star-schema model
of 12+ tables with DAX measures for year-over-year growth, rolling revenue and
customer concentration.

> **Note:** the dashboard file (`.pbix`) and screenshots have not been uploaded to
> this repository yet.

## 2. Table of Contents

1. [Project Title & Description](#1-northwind-sales-analysis-dashboard)
2. [Table of Contents](#2-table-of-contents)
3. [Project Overview](#3-project-overview)
4. [Features](#4-features)
5. [Screenshots / Demo](#5-screenshots--demo)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Project Structure](#8-project-structure)
9. [Installation & Setup](#9-installation--setup)
10. [Usage Guide](#10-usage-guide)
11. [API Documentation](#11-api-documentation)
12. [Database Schema](#12-database-schema)
13. [Testing](#13-testing)
14. [Security](#14-security)
15. [Contributing](#15-contributing)
16. [Contact & Acknowledgements](#16-contact--acknowledgements)

## 3. Project Overview

Northwind is a sample company that sells food products to customers worldwide.
This project models its orders, products, customers, employees and suppliers in
Power BI to answer: how are sales growing, which products and regions drive
revenue, and how dependent is the business on a few customers?

The main finding: **a handful of customers drive most of the revenue**, a
concentration risk the business should know about.

## 4. Features

- Star-schema data model built from 12+ Northwind tables.
- 6 DAX measures, including year-over-year growth, rolling revenue and customer concentration.
- Data preparation in Power Query.
- Interactive dashboard for sales trends, top customers and products.

## 5. Screenshots / Demo

Screenshots will be added together with the `.pbix` file.

## 6. Technology Stack

Power BI Desktop, DAX, Power Query, the Northwind sample database.

## 7. System Architecture

```text
Northwind database (orders, order details, products, categories, customers,
employees, suppliers, shippers, …)
        │  Power Query: clean and shape
        ▼
Star schema: fact Order Details ── dimensions Date, Product, Customer, Employee, Shipper
        │  DAX measures
        ▼
Power BI dashboard
```

## 8. Project Structure

```text
NorthWind-Sales-Analysis-Dashboard/
├── LICENSE
└── README.md
```

(The `.pbix` dashboard and screenshots will be added here.)

## 9. Installation & Setup

1. Install Power BI Desktop (Windows).
2. Clone the repository: `git clone https://github.com/Orange5994/NorthWind-Sales-Analysis-Dashboard.git`
3. Open the `.pbix` file once it is uploaded.

## 10. Usage Guide

Open the dashboard, use the slicers (year, category, country) to filter, and hover
over any visual for details.

## 11. API Documentation

Not applicable.

## 12. Database Schema

Star schema: the **Order Details** fact table (quantity, unit price, discount)
joined to the **Orders**, **Products**/**Categories**, **Customers**,
**Employees**, **Suppliers** and **Shippers** dimensions, plus a date table.

## 13. Testing

Measures were checked against totals calculated directly in the source tables.

## 14. Security

Uses only the public Northwind sample data.

## 15. Contributing

Suggestions are welcome as issues.

## 16. Contact & Acknowledgements

- Author: **Sahil Kumar** · GitHub [@Orange5994](https://github.com/Orange5994)
- Northwind sample database by Microsoft.

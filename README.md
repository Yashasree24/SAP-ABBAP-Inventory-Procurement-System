# SAP ABAP Inventory & Procurement Management System

## Project Overview

Developed an SAP ABAP-based Inventory and Procurement Management System using Module Pool Programming.

The application manages:

* Products
* Vendors
* Purchase Requests

and includes:

* Low Stock Monitoring
* Smart Reorder Recommendation
* ALV Reports

---

## Features

### Product Management

* Add Product
* View Product
* Update Product
* Delete Product
* View All Products (ALV)

### Vendor Management

* Add Vendor
* View Vendor
* Update Vendor
* Delete Vendor
* View All Vendors (ALV)

### Purchase Request Management

* Add Purchase Request
* View Purchase Request
* Update Purchase Request
* Delete Purchase Request
* View All Purchase Requests (ALV)

### Additional Features

* Low Stock Report
* Smart Reorder Recommendation

---

## Technologies Used

* SAP ABAP
* Module Pool Programming
* Open SQL
* ALV Grid
* Screen Painter
* Menu Painter
* Internal Tables

---

## Database Tables

### ZPRODUCT_MASTER

* PRODUCT_ID
* PRODUCT_NAME
* CATEGORY
* PRICE
* STOCK
* VENDOR_ID

### ZVENDOR_MASTER

* VENDOR_ID
* VENDOR_NAME
* PHONE
* EMAIL
* CITY

### ZPURCHASE_REQ

* REQ_ID
* PRODUCT_ID
* QUANTITY
* STATUS
* CREATED_BY

---

## Business Flow

Product Management
→ Vendor Management
→ Purchase Requests
→ Low Stock Monitoring
→ Smart Reorder Recommendation

---

## Screenshots

Refer to the screenshots folder for SAP GUI screens and ALV reports.

# ECHO DATA HUB

**An Online Mobile Data Bundle Sales Platform**

[Visit the Live Website](https://echo-datahub.onrender.com)

## Project Overview

ECHO DATA HUB is an online platform developed to make purchasing mobile data bundles more convenient for customers in Ghana. Customers can browse available data packages, select a bundle, make payments online and track their orders.

The application was built with Python and Django. It integrates with Paystack for payment processing and MyDataGigs for data bundle fulfilment.

## Key Features

- **Data bundle catalogue:** Displays available mobile data packages across supported networks, including MTN, Telecel and AT.
- **Online checkout:** Allows customers to select a package and provide the beneficiary's phone number. A customer email address can also be provided optionally.
- **Payment integration:** Uses Paystack to process and verify customer payments.
- **Order fulfilment:** Connects to the MyDataGigs API to submit paid orders for processing and delivery.
- **Order tracking:** Allows customers to look up recent orders using the beneficiary phone number.
- **Administrative dashboard:** Provides order and package management through Django's administration interface.
- **Supplier status synchronisation:** Retrieves order statuses from MyDataGigs and updates the corresponding ECHO DATA HUB order records.
- **Manual order management:** Allows an administrator to manage exceptional orders, including manually marking an order as Failed.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Django | Backend web framework |
| HTML | Webpage structure |
| CSS | Styling and presentation |
| JavaScript | Frontend interactions |
| PostgreSQL (Neon) | Live relational database |
| Paystack API | Online payment processing and verification |
| MyDataGigs API | Data bundle order submission and delivery-status lookup |
| Git and GitHub | Version control and project documentation |
| Render | Application hosting and deployment |
| Gunicorn | WSGI application server |

## How the Application Works

1. A customer visits the website and chooses a data bundle.
2. The customer enters the beneficiary's phone number and proceeds to checkout.
3. Paystack processes the payment.
4. Django verifies the payment and submits the paid order to MyDataGigs.
5. MyDataGigs processes the order and handles bundle delivery.
6. ECHO DATA HUB retrieves the supplier's order status and updates its order record.
7. The customer can use the order-tracking page to check recent orders associated with the beneficiary phone number.

## Order Status Management

The application maintains separate payment and order statuses.

The order statuses displayed in the administrative dashboard are:

- **Awaiting Process**
- **In Progress**
- **Rejected**
- **Delivered**
- **Failed** — an administrator can use this status as a manual override. Automatic supplier-status checks do not overwrite an order while it is marked Failed.

## Screenshots

Screenshots of the live application will be added here.

### Homepage

_Add homepage screenshot here._

### Data Bundle Catalogue

_Add data bundle catalogue screenshot here._

### Checkout

_Add checkout screenshot here._

### Order Tracking

_Add order tracking screenshot here._

### Administrative Dashboard

_Add Django admin screenshot here._

## Live Application

**Website:** [https://echo-datahub.onrender.com](https://echo-datahub.onrender.com)

## Project Information

ECHO DATA HUB is a practical web application project demonstrating backend web development, relational database management, third-party API integration, online payment processing, order fulfilment workflows and deployment of a Django application.

---

**Repository purpose:** Project portfolio and documentation only. This repository contains no application source code.

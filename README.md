# ECHO DATA HUB

**A Django-powered online data bundle shop built for customers in Ghana.**

ECHO DATA HUB is an online platform that lets customers browse data packages across supported mobile networks, select a bundle, pay securely through Paystack, and check an order using the beneficiary phone number. The application connects to the MyDataGigs supplier API to submit eligible paid orders and synchronise delivery progress.

**Live website:** https://echo-datahub.onrender.com  
**Source code:** Maintained in a private repository.

## Main features

- Browse data packages for MTN, Telecel, AT iShare and AT Big Data.
- Display package-specific selling prices managed through the Django administration interface.
- Checkout with a beneficiary phone number and optional customer email address.
- Initialise and verify Paystack payments, with webhook support for payment confirmation.
- Submit eligible paid orders to the MyDataGigs supplier API.
- Check supplier delivery progress and reflect supplier statuses in the order record.
- Allow customers to look up recent orders using the beneficiary phone number.
- Manage data packages and orders through Django Admin.

## Technology stack

- **Backend:** Python, Django
- **Database:** PostgreSQL (Neon)
- **Payments:** Paystack
- **Bundle supplier integration:** MyDataGigs REST API
- **Deployment:** Render
- **Frontend:** HTML, CSS, Django templates

## System architecture

```mermaid
flowchart TD
    A[Customer - Web Browser] --> B[Django Application - Render]
    B <--> C[PostgreSQL - Neon]
    B <--> D[Paystack Payment API]
    B <--> E[MyDataGigs Supplier API]
```

## How the order flow works

1. A customer selects a network and data package.
2. The customer enters the recipient's phone number and proceeds to Paystack checkout.
3. The application verifies the payment before treating the order as paid.
4. An eligible paid order is submitted to MyDataGigs for fulfilment.
5. Supplier status updates are reflected in the application, and the customer can check progress on the Track Order page.
6. When the supplier wallet balance is insufficient to fulfil an order, manual intervention is required to fund the wallet and complete the delivery.

## Screenshots

### Customer experience

| Homepage | MTN bundles |
|---|---|
| ![ECHO DATA HUB homepage](screenshots/homepage.jpg) | ![MTN data bundles](screenshots/mtn-bundles.jpg) |

| Telecel bundles | AT iShare bundles |
|---|---|
| ![Telecel data bundles](screenshots/telecel-bundles.jpg) | ![AT iShare data bundles](screenshots/at-ishare-bundles.jpg) |

| AT Big Data bundles | Checkout |
|---|---|
| ![AT Big Data bundles](screenshots/at-big-data-bundles.jpg) | ![Checkout page](screenshots/checkout.jpg) |

### Order tracking and administration

| Order tracking | Django admin dashboard |
|---|---|
| ![Order tracking page](screenshots/order-tracking.jpg) | ![Django admin dashboard](screenshots/admin-dashboard.jpg) |

**Order management:** the following admin screenshot has customer identifiers and transaction amounts concealed for privacy.

![Redacted Django order list](screenshots/admin-orders-redacted.jpg)

## Notes

- The screenshots are included for demonstration and portfolio purposes.
- Administrative order information in the public screenshot has been redacted.
- No API keys, payment secrets, database credentials or customer contact details is committed to this repository.

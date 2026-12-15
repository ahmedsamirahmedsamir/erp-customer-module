<img align="right" src=".github/icon.svg" width="84" height="84" alt="Two customer silhouettes beside a heart">

# ERP Customer Module

[Discussions](https://github.com/ahmedsamirahmedsamir/erp-customer-module/discussions) · [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

A comprehensive customer relationship management (CRM) module for the LinearBits ERP system.

## Features

- Customer database and profiles
- Order history and analytics
- Loyalty program management
- Support ticket system
- Customer communication
- Sales analytics and reporting

## Installation

This module can be installed through the LinearBits ERP Marketplace or directly from GitHub.

## Usage

Once installed, the Customer module will be available in your ERP navigation menu under "Customers".

## API Endpoints

- `GET /api/v1/customers` - List customers
- `POST /api/v1/customers` - Create customer
- `PUT /api/v1/customers/{id}` - Update customer
- `GET /api/v1/customers/{id}/orders` - Customer order history
- `GET /api/v1/customers/{id}/loyalty` - Loyalty program data
- `GET /api/v1/customers/{id}/tickets` - Support tickets
- `POST /api/v1/customers/{id}/tickets` - Create support ticket

## Permissions

- `customers.view` - View customers
- `customers.create` - Create customers
- `customers.edit` - Edit customers
- `customers.delete` - Delete customers
- `customers.orders.view` - View customer orders
- `customers.loyalty.view` - View loyalty data
- `customers.tickets.view` - View support tickets
- `customers.tickets.create` - Create support tickets

## Database Tables

This module uses the following database tables:
- `customers` - Customer profiles
- `customer_addresses` - Customer addresses
- `customer_contacts` - Customer contact information
- `customer_orders` - Customer order history
- `customer_loyalty` - Loyalty program data
- `support_tickets` - Support ticket system
- `customer_communications` - Communication history

## License

See the [MIT License](LICENSE).

## Support

[Ask a question](https://github.com/ahmedsamirahmedsamir/erp-customer-module/discussions) or [report a bug](https://github.com/ahmedsamirahmedsamir/erp-customer-module/issues/new/choose). See [Support](SUPPORT.md) for what to include.

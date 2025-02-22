# Local Development Setup

See project [README](https://github.com/citizenkanineapp/citizenkanineapp?tab=readme-ov-file#getting-started-local-development-environment)

# Sandbox Quickbooks Account

Sandbox QB Acct mocks the CK QB Acct for development and testing purposes.

Access via [Intuit Developer Portal](https://developer.intuit.com/sandbox-companies)

## Customers

Customers can be viewed via the sidebar menu

> Customer & Leads \> Customers

Client data entry *must* conform to the following guidelines:

### Client Contact and Address

Multiple client names can be separated by a comma in NAME field.

Multiple emails can be separated by a comma in EMAIL field.

Phone numbers can be added to the PHONE NUMBER (primary) and MOBILE NUMBER (secondary) fields.

![](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/documentation/images/qb_customers_contacts.png)

### Dogs and Scheduled Walks

Dogs and scheduled walk days are recorded in the NOTES AND ATTACHMENTS field. Days of week MUST be written as:
> * Mon
> * Tues
> * Wed
> * Thurs
> * Fri

"Tue" or "Thu" will not be written properly.

For multiple dogs/days:

> Dog1, Dog2, - Mon, Tues, Wed, Thurs, Fri

or for single dogs/single days:

> Dog - Wed

"Ad Hoc" dogs (dogs belonging to clients who are only walked on an ad-hoc basis) must be recorded in the CITY field of the SHIPPING ADDRESS

![](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/documentation/images/qb_customer_dogs.png)

### Pickup Instructions

Pickup instructions must be recorded in the STREET ADDRESS 1 field of SHIPPING ADDRESS (see above)

## Services

Services can be viewed in via the sidebar menu

> Sales \> Products & Services

Services names must NOT be changed without altering code in the app to exact matches **SEE SERVER**

![](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/documentation/images/qb_products_details1.png)

All services are a sub-product of the 'Group Dog Walking' service

![](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/documentation/images/qb_products_details2.png)

## Invoices

Invoice can be viewed via the sidebar menu

> Sales \> Invoices

When CK submits and sends invoice from the CK QB account, QB should send an automated email that includes a button-link that allows clients to "Review and Pay".

This does not occur via the Sandbox QB account.

## Settings

Both ACH and Credit Cards must be labelled as acceptable payments.

![](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/documentation/images/qb_payments_settings.png)
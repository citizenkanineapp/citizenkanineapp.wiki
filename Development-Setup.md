See project [README](https://github.com/citizenkanineapp/citizenkanineapp?tab=readme-ov-file#citizen-kanine)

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

Dogs and scheduled walk days are recorded in the NOTES AND ATTACHMENTS field.

For multiple dogs/days:

> Dog1, Dog2, - Mon, Tue, Wed, Thurs, Fri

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
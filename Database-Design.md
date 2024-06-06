# Products Database

## Products Table
- ID
- JSON
  - Product name
  - Description
  - Category
  - Rating
  - Price
  - Stock
  - Images


# Accounts Database

## Accounts Table

* ID
* JSON
  - email
  - name
  - pwhash (crypt 87)
  - role (**role is a string, so can only store one role per account)
  - address
  - status

## API Key Table
- account_id - ref account table ID
- api_key 
- active (bool)

# Orders Database

## Orders

* id
* vendor_id
* shopper_id
* order_status
* data
  - products (products ids)
  - order date

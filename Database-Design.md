# Products Database

## Products Table

* UUID
* Picture
* Vendor ID
* Vendor Name
* JSON

    * Price
    * Product name
    * Description
    * Category
    * Rating
    * Number of reviews
    * Stock




# Accounts Database

## Accounts Table

* id
* data

    * email
    * name
    * pwhash (crypt 87)
    * role (**role is a string, so can only store one role per account)




Address Table





# Orders Database

## Orders

* id
* vendor_id
* shopper_id
* order_status
* data

    * product (id of product)




Reviews
# Account Service

Port Number in Docker: 5433:5432\
Local Host Port: 3011

## Api Documentation

**POST /authenticate** 
- Logs user in
- Accepts: `{email: string, password: string} `
- Returns: `{
   "id": "string",
   "name": "string",
   "role": "string",
   "accessToken": "string"
  }`
- Codes  : 200 OK, 401 Unauthorized

**GET /api/v0/authenticate** \
- Checks access token of user
- Returns: 

**POST /api/v0/account** \
Creates account

### Development Testing Accounts

| email | password | role |
|-------|----------|------|
| molly@books.com | mollymember | shopper |
| anna@books.com | annaadmin | admin |
| vivian@books.com | vivianvendor | vendor |

# Product Service

Port Number in Docker: 5434:5432\
Local Host Port: 3012

## API Documentation

**GET /api/v0/product** \
Retrieves all products

**GET /api/v0/product/{productId}** \
Retrieves the product specified by the productId

**POST /api/v0/product** \
Create a new product

**DELETE /api/v0/product/{productId}** \
Deletes a product with the specified productId if it exists

# Order Service

Port Number in Docker: 5435:5432\
Local Host Port: 3013

## Api Documentation

**POST /order** \
Create a new order

**GET /api/v0/order/{Id}** \
Gets orders by ID of vendor or shopper

**GET /api/v0/order/{orderId}** \
Gets an order by ID

**PUT /api/v0/order/{orderId}** \
Updates the status of an order
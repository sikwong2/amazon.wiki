# Account Service

Port Number in Docker: 5433:5432\
Local Host Port: 3011

## Api Documentation

### Auth 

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

**GET /api/v0/authenticate** 
Checks access token of user  

### Member

**POST /api/v0/account**  
Creates account  

**GET /api/v0/account/vendorstatus?id**  
Gets vendor status as a boolean  

**POST /api/v0/account/approvevendor?id**  
Approves vendor with id  

**GET /api/v0/account/{memberId}**  
Gets account info from id  

### API Key

**GET /api/v0/apikey/getallkeys**  
Gets all keys as an array

**GET /api/v0/apikey/getvendorkeys?id**  
Gets all vendor keys from vendor with id as an array

**GET /api/v0/apikey/createkey?id**  
Creates API key for vendor with id  

**GET /api/v0/apikey/activatekey?key**  
Activates apikey to true

**GET /api/v0/apikey/deactivatekey?key**  
Deactivates apikey to false

**GET /api/v0/apikey/checkkey?key**  
Checks if API key is valid or not, returns sessionuser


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

**GET /api/v0/product?page&size&order&sort** \
Retrieves all products based on page, size, order (by price, stock, etc), and sort (ASC | DESC)

**GET /api/v0/product/{productId}** \
Retrieves the product specified by the productId

**POST /api/v0/product** \
Create a new product

**DELETE /api/v0/product/{productId}** \
Deletes a product with the specified productId if it exists

**GET /api/v0/product/category/{category}?page&size&order&sort** \
Gets product in specific category  

**GET /api/v0/product/name/{name}?page&size&order&sort** \
Gets product by name  


# Order Service

Port Number in Docker: 5435:5432\
Local Host Port: 3013

## Api Documentation  

### Order

**POST /order** \
Create a new order

**GET /api/v0/order/{Id}** \
Gets orders by ID of vendor or shopper

**GET /api/v0/order/{orderId}** \
Gets an order by ID

**PUT /api/v0/order/{orderId}** \
Updates the status of an order  

### Orders  

**GET /api/v0/orders/vendor/{id}** \
Gets all orders under vendor id  

**GET /api/v0/orders/shopper/{id}** \
Gets all orders under shopper id  

**DELETE /api/v0/orders/{orderId}** \
Deletes orders under orderId

**GET /api/v0/shopper/{shopperId}/{status}** \
Gets all orders under shopper's id's status. 

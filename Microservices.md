# Account Service

Port Number in Docker: 5433:5432\
Local Host Port: 3011

## Api Documentation

### Auth 

**POST `/authenticate`** 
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

### Product
GET `/api/v0/product?page&size&order&sort`
- Retrieves all products based on page, size, order (by price, stock, etc.) and sort (ASC|DESC)
- Parameters: (all optional)
  - `page` - page number
  - `size` - items per page
  - `order` - 'price' | 'name' | 'stock' | 'image' | 'rating' | 'category'
  - `sort` - 'ASC' | 'DESC'
- Returns:
  ```json
  [
    {
      "id": "string",
      "data": {
        "description": [
          "string"
        ],
        "category": [
          "string"
        ],
        "rating": 0,
        "image": [
          "string"
        ],
        "stock": 0,
        "price": 0,
        "name": "string"
      }
    }
  ]
  ```
- Codes: 200 Ok


GET `/api/v0/product/{productId}`
- Retrieves the product specified by the `productId`
- Parameters: `productId` - ID of product
- Returns: 
  ```json
  [
    {
      "id": "string",
      "data": {
        "description": [
          "string"
        ],
        "category": [
          "string"
        ],
        "rating": 0,
        "image": [
          "string"
        ],
        "stock": 0,
        "price": 0,
        "name": "string"
      }
    }
  ]
  ```
- Codes: 200 Ok


POST `/api/v0/product`
- Create a new product
- Parameters: 
  ```json
  {
    "name": "string",
    "price": 0,
    "stock": 0,
    "image": [
      "string"
    ],
    "rating": 0,
    "category": [
      "string"
    ],
    "description": [
      "string"
    ]
  }
  ```
- Returns:  
    ```json
    {
      "id": "string",
      "data": {
        "description": [
          "string"
        ],
        "category": [
          "string"
        ],
        "rating": 0,
        "image": [
          "string"
        ],
        "stock": 0,
        "price": 0,
        "name": "string"
      }
    }
  ```
- Codes: 201 Created


DELETE `/api/v0/product/{productId}`
- Deletes a product given its id
- Parameters: `productId` - ID of product
- Returns: 
  ```json
  {
    "id": "string",
    "data": {
      "description": [
        "string"
      ],
      "category": [
        "string"
      ],
      "rating": 0,
      "image": [
        "string"
      ],
      "stock": 0,
      "price": 0,
      "name": "string"
    }
  }
  ```
- Codes: 200 Ok


GET `/api/v0/product/category/{category}?page&size&order&sort`
- Returns products in specific category
- Parameters: 
  - `category` - name of category
  - `page` (optional) - page number
  - `size` (optional) - items per page
  - `order` (optional) - 'price' | 'name' | 'stock' | 'image' | 'rating' | 'category'
  - `sort` (optional) - 'ASC' | 'DESC'
- Returns: 
  ```json
  [
    {
      "id": "string",
      "data": {
        "description": [
          "string"
        ],
        "category": [
          "string"
        ],
        "rating": 0,
        "image": [
          "string"
        ],
        "stock": 0,
        "price": 0,
        "name": "string"
      }
    }
  ]
  ```
- Codes: 200 Ok

GET `/api/v0/product/name/{name}?page&size&order&sort`
- Gets product by name
- Parameters: 
  - `name` - name of product
  - `page` (optional) - page number
  - `size` (optional) - items per page
  - `order` (optional) - 'price' | 'name' | 'stock' | 'image' | 'rating' | 'category'
  - `sort` (optional) - 'ASC' | 'DESC'
- Returns: 
  ```json
  [
    {
      "id": "string",
      "data": {
        "description": [
          "string"
        ],
        "category": [
          "string"
        ],
        "rating": 0,
        "image": [
          "string"
        ],
        "stock": 0,
        "price": 0,
        "name": "string"
      }
    }
  ]
  ```
- Codes: 200 Ok

### Category
GET `/api/v0/category`
- Returns all categories (id + name of category)
- Parameters: none
- Returns: `[{"id": "string", "name": "string"}]`
- Codes: 200 Ok

GET `/api/v0/category/{productId}`
- Returns a product's categories (id + name of category)
- Parameters: `productId` - ID of product
- Returns: `[{"id": "string", "name": "string"}]`
- Codes: 200 Ok

GET `/api/v0/category/name/{categoryId}`
- Returns name of category given its id
- Parameters: `categoryId` - ID of category
- Returns: string
- Codes: 200 Ok, 404 Category Not Found

GET `/api/v0/category/id/{categoryname}`
- Returns id of category given its name
- Parameters: `categoryname` - name of category
- Returns: string
- Codes: 200 Ok, 404 Category Not Found

POST `/api/v0/category`
- Create a new category
- Parameters: `{"name": "string"}` - name of category (body)
- Returns: `{"id": "string", "name": "string"}`
- Codes: 201 Category Created, 209 Category Exists

DELETE `/api/v0/category/{category}`
- Delete a category by name
- Parameters: `categoryName` - string
- Returns: none
- Codes: 204 Deleted Category, 404 Category Not Found

DELETE `/api/v0/category/id/{category}`
- Delete a category by id
- Parameters: `categoryId` - string
- Returns: none
- Codes: 204 Deleted Category, 404 Category Not Found

# Order Service

Port Number in Docker: 5435:5432\
Local Host Port: 3013

## Api Documentation  

### Order

POST `/api/v0/order`
- Create a new order
- Parameters: 
  ```json
  {
    "orderStatus": "string",
    "vendorId": "string",
    "shopperId": "string",
    "products": [
      "string"
    ]
  }
  ```
- Returns: `{"orderId": "string"}`
- Codes: 201 Created, 401 Unauthorized

GET `/api/v0/order/{orderId}`
- Gets order by id
- Parameters: `orderId` - ID of order
- Returns:
  ```json
  {
    "orderStatus": "string",
    "vendorId": "string",
    "shopperId": "string",
    "products": [
      "string"
    ]
  }
  ```
- Codes: 200 Ok

PUT `/api/v0/order/{orderId}`
- Update order status 
- Parameters: 
  - `orderId` - ID of order
  - `{"status": "string"}` - new order status
- Returns:
  ```json
  {
    "orderStatus": "string",
    "vendorId": "string",
    "shopperId": "string",
    "products": [
      "string"
    ]
  }
  ```
- Codes: 200 Ok, 404 Order Not Found

### Orders  

GET `/api/v0/orders/vendor/{Id}`
- Gets all orders associated with a vendor id
- Parameters: `Id` - ID of vendor
- Returns:
  ```json
  [
    {
      "orderDate": "2024-07-29T06:34:54.497Z",
      "orderStatus": "string",
      "vendorId": "string",
      "shopperId": "string",
      "products": [
        "string"
      ],
      "orderId": "string"
    }
  ] 
  ```
- Codes: 200 Ok

GET `/api/v0/orders/shopper/{Id}`
- Gets all orders associated with a shopper id
- Parameters: `Id` - ID of shopper
- Returns:
  ```json
  [
    {
      "orderDate": "2024-07-29T06:34:54.497Z",
      "orderStatus": "string",
      "vendorId": "string",
      "shopperId": "string",
      "products": [
        "string"
      ],
      "orderId": "string"
    }
  ] 
  ```
- Codes: 200 Ok

DELETE `/api/v0/orders/{orderId}`
- Delete order
- Parameters: `orderId` - ID of order
- Returns:
  ```json
  {
    "orderDate": "2024-07-29T06:34:54.497Z",
    "orderStatus": "string",
    "vendorId": "string",
    "shopperId": "string",
    "products": [
      "string"
    ],
    "orderId": "string"
  }
  ```
- Codes: 200 Ok

**GET /api/v0/orders/shopper/{shopperId}/{status}** \
Gets all orders under shopper's id's status. 

GET `/api/v0/orders/shopper/{shopperId}/{status}`
- Gets all orders associated with a shopper with a specific order status
- Parameters: 
  - `shopperId` - ID of shopper
  - `status` - order status
- Returns:
  ```json
  [
    {
      "orderDate": "2024-07-29T06:34:54.497Z",
      "orderStatus": "string",
      "vendorId": "string",
      "shopperId": "string",
      "products": [
        "string"
      ],
      "orderId": "string"
    }
  ] 
  ```
- Codes: 200 Ok

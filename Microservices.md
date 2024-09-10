# Account Service

Port Number in Docker: 5433:5432\
Local Host Port: 3011

## API Documentation

### Authenticate

POST `/api/v0/authenticate`
- Authenticates and logs user in
- Parameters: `{"email": "string", "password": "string"} `
- Returns: 
  ```json
  {
    "id": "string", 
    "name": "string", 
    "role": "string",
    "accessToken": "string"
  }
  ```
- Codes: 200 OK, 401 Unauthorized 

GET `/api/v0/authenticate`
- Verifies access token
- Parameters: `accessToken` - JSON web token
- Returns: 
  ```json
  {
    "id": "string", 
    "role": "string",
  }
  ```
- Codes: 200 OK, 401 Unauthorized

### Account (Member)

POST `/api/v0/account`
- Creates an account
- Parameters: 
  ```json
    {
      "email": "string",
      "name": "string", 
      "password": "string",
      "role": "string",
    }
  ```
- Returns: 
  ```json
  {
    "id": "string", 
    "email": "string",
    "name": "string", 
    "role": "string",
    "status": true
  }
  ```
- Codes: 201 Account Created, 409 Account Exists

GET `/api/v0/account/vendorstatus?id`
- Return vendor status 
- Parameters: `id` - ID of vendor account
- Returns: bool
- Codes: 200 Ok, 401 Unauthorized

GET `/api/v0/account/unapprovedvendors`
- Return unapproved vendor accounts 
- Parameters: none
- Returns: 
  ```json
  {
    [
      "id": "string",
      "email": "string",
      "name": "string",
      "role": "string",
      "status": boolean
    ]
  }
  ```
- Codes: 200 Ok, 401 Unauthorized

POST `/api/v0/account/approvevendor?id`
- Approves vendor account
- Parameters: `id` - ID of vendor account
- Returns: 
  ```json
  {
    "id": "string",
    "email": "string",
    "name": "string",
    "role": "string",
    "status": boolean
  }
  ```
- Codes: 200 Ok, 401 Unauthorized


GET `/api/v0/account/{memberId}`
- Return name + address of account
- Parameters: `memberId` - ID of account
- Returns: 
  ```json
  {
    "name": "string",
    "address": "string",
  }
  ```
- Codes: 200 Good, 400 Bad

### API Key

GET `/api/v0/apikey/getallkeys`
- Returns all api keys
- Parameters: none
- Returns: 
  ```json
  [
    {
      "account_id": "string",
      "api_key": "string",
      "active": boolean
    }
  ]
  ```
- Codes: 200 Ok, 401 Unauthorized

GET `/api/v0/apikey/getvendorkeys?id`
- Returns all vendor keys associated with vendor id
- Parameters: `id` - vendor id
- Returns: 
  ```json
  [
    {
      "account_id": "string",
      "api_key": "string",
      "active": boolean
    }
  ]
  ```
- Codes: 200 Ok, 401 Unauthorized

GET `/api/v0/apikey/createkey?id`
- Creates an API key for vendor
- Parameters: `id` - vendor id
- Returns: 
  ```json
    {
      "account_id": "string",
      "api_key": "string",
      "active": boolean
    }
  ```
- Codes: 201 Created, 401 Unauthorized

GET `/api/v0/apikey/activatekey?key`
- Activates an API key
- Parameters: `key` - API key
- Returns: `boolean`
- Codes: 200 API Key Activated, 401 Unauthorized

GET `/api/v0/apikey/deactivatekey?key`
- Deactivates an API key
- Parameters: `key` - API key
- Returns: `boolean`
- Codes: 200 API Key Deactivated, 401 Unauthorized

GET `/api/v0/apikey/activatekey?key`
- Checks if API key is valid or not
- Parameters: `key` - API key
- Returns: `{"id": "string"}`
- Codes: 200 API Key Validated, 401 Unauthorized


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

### Review
GET `/api/v0/review/product/{productId}`
- Gets all reviews associated with a product
- Parameters: 
  - `productId` - string
- Queries:
  - `page` - number
  - `size` - number
  -  `sortByHelpful` - boolean
- Returns:
```json
[
  {
    "id": "string",
    "shopper_id": "string",
    "product_id": "string",
    "images": [
      "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
    ],
    "content": "string",
    "title": "string",
    "posted": "2024-08-03T08:11:54.385Z",
    "name": "string",
    "rating": 0,
    "total_likes": 0
  }
]
```
- Codes: 200 Success

GET `/api/v0/review/shopper/{shopperId}`
- Gets all reviews associated with a shopper
- Parameters: 
  - `shopperId` - string
- Query:
  - `page` - number
  - `size` - number
- Returns:
```json
[
  {
    "id": "string",
    "shopper_id": "string",
    "product_id": "string",
    "images": [
      "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
    ],
    "content": "string",
    "title": "string",
    "posted": "2024-08-03T08:11:54.385Z",
    "name": "string",
    "rating": 0,
    "total_likes": 0
  }
]
```
- Codes: 200 Success

GET `/api/v0/review/rating/{productId}`
- Gets the average rating from all reviews, excluding ratings with 0 stars (no rating)
- Parameters: `productId` - string
- Returns: 
```json
 {
  "average": 0,
  "total": 0,
  "fiveStar": 0,
  "fourStar": 0,
  "threeStar": 0,
  "twoStar": 0,
  "oneStar": 0
 }
 ```
- Codes: 200 Success

POST `/api/v0/review/create/{shopperId}/{productId}`
- Creates a review. Only one review per product can exist.
- Parameters: 
  - `shopperId` - string
  - `productId` - string
- Body:
``` json
{
  "images": [
    "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
  ],
  "content": "string",
  "rating": 0,
  "title": "string",
  "name": "string"
}
```
- Returns: 
``` json
{
  "id": "string",
  "shopper_id": "string",
  "product_id": "string",
  "images": [
    "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
  ],
  "content": "string",
  "title": "string",
  "posted": "2024-08-03T08:18:05.165Z",
  "name": "string",
  "rating": 0,
  "total_likes": 0
}
```
- Codes: 201 Created, 409 Review Already Exists

DELETE `/api/v0/review/{reviewId}`
- Deletes a review 
- Parameters: `reviewId` - string
- Returns:
``` json
{
  "id": "string",
  "shopper_id": "string",
  "product_id": "string",
  "images": [
    "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
  ],
  "content": "string",
  "title": "string",
  "posted": "2024-08-03T08:22:49.364Z",
  "name": "string",
  "rating": 0,
  "total_likes": 0
}
```
- Codes: 200 Deleted

PUT `/api/v0/review/edit/{reviewId}`
- Edits a review's content, title, and/or rating
- Parameters: 
  - `reviewId` - string
  - `content` - string
  - `title` - string
  - `rating` - number
- Returns: 
``` json
{
  "id": "string",
  "shopper_id": "string",
  "product_id": "string",
  "images": [
    "https://uploads.dailydot.com/2023/12/crying-cat-meme.jpg?auto=compress&fm=pjpg"
  ],
  "content": "string",
  "title": "string",
  "posted": "2024-08-03T08:22:49.364Z",
  "name": "string",
  "rating": 0,
  "total_likes": 0
}
```
- Codes: 201 Edited, 400 Empty Query

# Order Service

Port Number in Docker: 5435:5432\
Local Host Port: 3013

## API Documentation  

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

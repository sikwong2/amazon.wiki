<h1 dir="auto" data-sourcepos="1:1-1:17">Account Service</h1>
<p dir="auto" data-sourcepos="3:1-4:21">Port Number in Docker: 5433:5432<br data-sourcepos="3:33-3:34">
Local Host Port: 3011</p>
<h2 dir="auto" data-sourcepos="6:1-6:20">
<a id="user-content-api-documentation" class="anchor" aria-hidden="true" href="#api-documentation"></a>Api Documentation</h2>
<p dir="auto" data-sourcepos="8:1-9:12"><strong data-sourcepos="8:1-8:29">POST /api/v0/authenticate</strong> <br data-sourcepos="8:31-8:32">
Logs user in</p>
<p dir="auto" data-sourcepos="11:1-12:27"><strong data-sourcepos="11:1-11:28">GET /api/v0/authenticate</strong> <br data-sourcepos="11:30-11:31">
Checks access token of user</p>
<p dir="auto" data-sourcepos="14:1-15:15"><strong data-sourcepos="14:1-14:24">POST /api/v0/account</strong> <br data-sourcepos="14:26-14:27">
Creates account</p>
<h3 dir="auto" data-sourcepos="17:1-17:32">
<a id="user-content-development-testing-accounts" class="anchor" aria-hidden="true" href="#development-testing-accounts"></a>Development Testing Accounts</h3>

email | password | role
-- | -- | --
molly@books.com | mollymember | shopper
anna@books.com | annaadmin | admin
vivian@books.com | vivianvendor | vendor


<h1 dir="auto" data-sourcepos="25:1-25:17">
<a id="user-content-product-service" class="anchor" aria-hidden="true" href="#product-service"></a>Product Service</h1>
<p dir="auto" data-sourcepos="27:1-28:21">Port Number in Docker: 5434:5432<br data-sourcepos="27:33-27:34">
Local Host Port: 3012</p>
<h2 dir="auto" data-sourcepos="30:1-30:20">
<a id="user-content-api-documentation-1" class="anchor" aria-hidden="true" href="#api-documentation-1"></a>API Documentation</h2>
<p dir="auto" data-sourcepos="32:1-33:22"><strong data-sourcepos="32:1-32:23">GET /api/v0/product</strong> <br data-sourcepos="32:25-32:26">
Retrieves all products</p>
<p dir="auto" data-sourcepos="35:1-36:48"><strong data-sourcepos="35:1-35:35">GET /api/v0/product/{productId}</strong> <br data-sourcepos="35:37-35:38">
Retrieves the product specified by the productId</p>
<p dir="auto" data-sourcepos="38:1-39:20"><strong data-sourcepos="38:1-38:24">POST /api/v0/product</strong> <br data-sourcepos="38:26-38:27">
Create a new product</p>
<p dir="auto" data-sourcepos="41:1-42:59"><strong data-sourcepos="41:1-41:38">DELETE /api/v0/product/{productId}</strong> <br data-sourcepos="41:40-41:41">
Deletes a product with the specified productId if it exists</p>
<h1 dir="auto" data-sourcepos="44:1-44:15">
<a id="user-content-order-service" class="anchor" aria-hidden="true" href="#order-service"></a>Order Service</h1>
<p dir="auto" data-sourcepos="46:1-47:21">Port Number in Docker: 5435:5432<br data-sourcepos="46:33-46:34">
Local Host Port: 3013</p>
<h2 dir="auto" data-sourcepos="49:1-49:20">
<a id="user-content-api-documentation-2" class="anchor" aria-hidden="true" href="#api-documentation-2"></a>Api Documentation</h2>
<p dir="auto" data-sourcepos="51:1-52:18"><strong data-sourcepos="51:1-51:22">POST /api/v0/order</strong> <br data-sourcepos="51:24-51:25">
Create a new order</p>
<p dir="auto" data-sourcepos="54:1-55:38"><strong data-sourcepos="54:1-54:26">GET /api/v0/order/{Id}</strong> <br data-sourcepos="54:28-54:29">
Gets orders by ID of vendor or shopper</p>
<p dir="auto" data-sourcepos="57:1-58:19"><strong data-sourcepos="57:1-57:31">GET /api/v0/order/{orderId}</strong> <br data-sourcepos="57:33-57:34">
Gets an order by ID</p>
<p dir="auto" data-sourcepos="60:1-61:30"><strong data-sourcepos="60:1-60:31">PUT /api/v0/order/{orderId}</strong> <br data-sourcepos="60:33-60:34">
Updates the status of an order</p>Account Service
Port Number in Docker: 5433:5432
Local Host Port: 3011

Api Documentation
POST /api/v0/authenticate 
Logs user in
GET /api/v0/authenticate 
Checks access token of user
POST /api/v0/account 
Creates account

Development Testing Accounts



email
password
role




[molly@books.com](mailto:molly@books.com)
mollymember
shopper


[anna@books.com](mailto:anna@books.com)
annaadmin
admin


[vivian@books.com](mailto:vivian@books.com)
vivianvendor
vendor




Product Service
Port Number in Docker: 5434:5432
Local Host Port: 3012

API Documentation
GET /api/v0/product 
Retrieves all products
GET /api/v0/product/{productId} 
Retrieves the product specified by the productId
POST /api/v0/product 
Create a new product
DELETE /api/v0/product/{productId} 
Deletes a product with the specified productId if it exists

Order Service
Port Number in Docker: 5435:5432
Local Host Port: 3013

Api Documentation
POST /api/v0/order 
Create a new order
GET /api/v0/order/{Id} 
Gets orders by ID of vendor or shopper
GET /api/v0/order/{orderId} 
Gets an order by ID
PUT /api/v0/order/{orderId} 
Updates the status of an order
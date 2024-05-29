# Vendor API


- GET /api/v0/order/{vendorId}
  - Returns: `[{products: string[], shopperId: string, vendorId: string, orderStatus: string}]`
  - Codes: 200 OK, 404 VEndor not found

- POST /api/v0/product
   - Request body:
     ```
     {
       "name": string,
       "price": number,
       "stock": number,
       "rating": number,
       "image": string[]
       "category": string[]
       "description": string[]
     }
     ```
  - Codes: 200 OK

- PUT /api/v0/orders/{orderId}
  - Request body: { "status": string }
  - Codes: 200 OK, 404 Order not found


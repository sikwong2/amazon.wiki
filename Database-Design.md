# Accounts Database

### Accounts Table
- `id` - UUID
- `data` - JSONB
  - `email`
  - `name`
  - `pwhash` (crypt 87)
  - `role` (\*\*role is a string, so can only store one role per account)
  - `address` (currently hardcoded)

### API Keys Table
- `account_id` - references Accounts table
- `api_key` - text
- `active` - boolean (default: true)

### History Table
- `account_id` - references Accounts table
- `product_id`- UUID
- `timestamp`

# Products Database

### Products Table
- `id` - UUID
- `data` - JSONB
  - `name` - string
  - `price` - number
  - `stock` - int
  - `rating` - number
  - `image` - array of strings
  - `description` - array of strings
  - `category` - array of strings

### Category Table
- `id` - UUID
- `name` - string

### Product-Category Junction Table
- `product_id` - references product table
- `category_id` - references category table
- primary key (`product_id`, `category_id`)

### Review Table
- `id` - UUID
- `shopper_id` - UUID
- `product_id` - UUID
- `data` - JSONB
  - `images` - array of images
  - `content` - string
  - `title` - string
  - `rating` - number
  - `name` - member name
  - `total_likes` - number

### Like Count Table
- `review_id` - UUID references review table
- `shopper_id` - UUID 


# Orders Database

### Order Table
- `id` - UUID
- `vendor_id` - UUID
- `shopper_id` - UUID
- `order_status` - ENUM (`pending`, `confirmed`, `shipped`, `delayed`, `out for delivery`, `delivered`, `cancelled`, `refunded`, `returned`)
- `data` - JSONB
  - `orderDate` - date
  - `products` - array of product IDs

# E-Commerce Product & Order Management REST API (FSD-MT2)

Repository: `FSD-MT2_CSE15_2500320100330`

## Setup Instructions
1. Install dependencies:
   ```bash
   npm install
   ```
2. Update `MONGO_URI` in `.env` if using MongoDB Atlas.
3. Start the server:
   ```bash
   npm start
   ```

## API Endpoints
### Module 1: Products (`/api/products`)
- `POST /api/products` - Add a new product
- `GET /api/products` - Retrieve all products
- `GET /api/products/:id` - Retrieve product by ID
- `PUT /api/products/:id` - Update product details
- `DELETE /api/products/:id` - Delete a product

### Module 2: Shopping Cart (`/api/cart`)
- `POST /api/cart` - Add a product to cart
- `GET /api/cart/:userName` - Retrieve cart items of a user
- `PUT /api/cart/:id` - Update product quantity
- `DELETE /api/cart/:id` - Remove an item from cart

### Module 3: Orders (`/api/orders`)
- `POST /api/orders` - Place a new order
- `GET /api/orders` - Retrieve all orders
- `GET /api/orders/:id` - Retrieve order by ID
- `PUT /api/orders/:id/status` - Update order status (`Shipped` or `Delivered`)

## Project Development
This project uses Node.js and Express.js to implement REST APIs for product and order management.

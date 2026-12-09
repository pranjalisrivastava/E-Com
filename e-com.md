This is a browser based website that is made only for one admin(vender) and his multilple customers
The core technologies that are going to use in it are node js, express js, react, vite, mongo db, multer,regex


User roles
Vendor (admin): the one seller, who manages the store
Customer: a person who browses and buys

1. Authentication (both roles)
FR-1: A customer can register with name, email and password.
FR-2: The vendor and customers can log in and log out.
FR-3: The vendor account is created in advance, with no public vendor sign-up.
FR-4: Only the vendor can access the admin pages.

2. Vendor
Product management
FR-5: Add a product with name, description, price, images, section (Men/Women), category, and stock quantity for each size.
FR-6: View a list of all products.
FR-7: The vendor can also change a product's section and category.
FR-8: Delete a product. Past orders still show its details.
FR-9: Upload, replace and remove product images.
Inventory
FR-10: View the current stock of every product.
FR-11: Update stock quantities.
FR-12: Highlight low-stock and out-of-stock products.
Orders
FR-13: View all orders with order ID, customer, date, total and status.
FR-14: View the details of an order, including items and delivery address.
FR-15: Update order status (Placed → confirmed → packed → Delivered, or Cancelled).
Sales charts 
FR-16: View a chart of daily sales for the last month.
FR-17: View total revenue, number of orders and units sold for that period.

3. Customer
Browsing
FR-18: View all products with image, name and price.
FR-19: View a product's details and availability.
Cart
FR-20: Add a product to the cart.
FR-21: Change quantities or remove items.
FR-22: View the cart with the total price.
FR-23: Prevent adding more than the available stock.
Ordering
FR-24: Enter a delivery address and phone number.
FR-25: Review and place the order.
FR-26: See an order confirmation.
My Orders
FR-27: View a list of their own past orders.
FR-28: View order details: items, quantities, prices, address, date and status.

4. System rules
FR-29: Reduce stock when an order is placed, and restore it if the order is cancelled.
FR-30: Save the price at the time of purchase, so later price changes don't affect old orders.
FR-31: Customers can see only their own orders.
FR-32: Cancelled orders are excluded from sales figures.

5. Product search (Customer)
FR-33: Search for products by name or keyword.
FR-34: See matching products with image, name and price.
FR-35: See a "No products found" message when nothing matches.

6. Men and Women sections (Customer)
FR-36: The frontend has two separate sections, Men and Women.
FR-37: Each section shows clickable category icons:
FR-38: Clicking an icon shows only the products in that section and category.
Changes to vendor requirements

Since you're selling clothing, you'll almost certainly need these:

FR-39: The customer selects a size (S, M, L, XL, or waist size for jeans) before adding to the cart.
FR-40: Stock is tracked separately for each size, so FR-10 to FR-12, FR-23 and FR-29 apply per size.
FR-41: The cart and order details show the selected size.
Non functional requirements->
NFR-1: Webpages should be responsive
NFR-2: Error handling and logging guidelines

{
  "database": "ecommerce_db",
  "type": "MongoDB",
  "notes": [
    "_id is MongoDB's automatic primary key. The spec's id, admin_id and order_id map to _id.",
    "ref means a stored ObjectId pointing to another collection. MongoDB does not enforce it, so the application keeps it consistent.",
    "Fields marked embedded are sub-documents stored inside their parent document, not separate collections."
  ],
  "collections": {
    "users": {
      "description": "Customer accounts",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "name": { "type": "string", "required": true },
        "email": { "type": "string", "required": true, "unique": true, "lowercase": true },
        "password_hash": { "type": "string", "required": true, "note": "bcrypt hash, never returned in API responses" },
        "phone_no": { "type": "string" },
        "role": { "type": "string", "enum": ["customer"], "default": "customer" }
      },
      "indexes": [{ "fields": { "email": 1 }, "unique": true }]
    },

    "addresses": {
      "description": "Saved shipping addresses of a user",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "user_id": { "type": "ObjectId", "required": true, "ref": "users._id" },
        "house_no": { "type": "string", "required": true },
        "street_name": { "type": "string", "required": true },
        "city": { "type": "string", "required": true },
        "state": { "type": "string", "required": true },
        "country": { "type": "string", "required": true },
        "pincode": { "type": "string", "required": true }
      },
      "indexes": [{ "fields": { "user_id": 1 } }]
    },

    "products": {
      "description": "Catalog items with embedded variants",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "name": { "type": "string", "required": true },
        "description": { "type": "string", "required": true },
        "fabric": { "type": "string" },
        "brand_name": { "type": "string" },
        "category": { "type": "string", "required": true, "examples": ["shirts", "t-shirts", "jeans", "skirts", "tops", "frocks"] },
        "gender": { "type": "string", "required": true, "enum": ["men", "women"] },
        "images": { "type": "array", "items": "string", "maxItems": 5, "note": "image URLs" },
        "variants": {
          "type": "array",
          "embedded": true,
          "note": "size, color and stock live here because one product has many size/color combinations",
          "items": {
            "_id": { "type": "ObjectId", "primaryKey": true },
            "size": { "type": "string", "required": true },
            "color": { "type": "string", "required": true },
            "stock": { "type": "number", "required": true, "min": 0 }
          }
        },
        "added_on": { "type": "date", "default": "now" },
        "updated_on": { "type": "date", "default": "now" }
      },
      is_deleted: { type: Boolean, default: false },
      "indexes": [
        { "fields": { "gender": 1, "category": 1 } }
      ]
    },

    "carts": {
      "description": "One cart per user, items embedded",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "user_id": { "type": "ObjectId", "required": true, "unique": true, "ref": "users._id" },
        "items": {
          "type": "array",
          "embedded": true,
          "items": {
            "product_id": { "type": "ObjectId", "required": true, "ref": "products._id" },
            "variant_id": { "type": "ObjectId", "required": true, "ref": "products.variants._id" },
            "quantity": { "type": "number", "required": true, "min": 1 }
          }
        }
      },
      "indexes": [{ "fields": { "user_id": 1 }, "unique": true }]
    },

    "orders": {
      "description": "Placed orders, items and shipping address embedded as snapshots",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "order_no": { "type": "string", "required": true, "unique": true, "example": "ORD-20261209-0001" },
        "user_id": { "type": "ObjectId", "required": true, "ref": "users._id" },
        "items": {
          "type": "array",
          "embedded": true,
          "note": "name and price are copied at purchase time so later product edits do not change old orders",
          "items": {
            "product_id": { "type": "ObjectId", "required": true, "ref": "products._id" },
            "variant_id": { "type": "ObjectId", "required": true, "ref": "products.variants._id" },
            "name": { "type": "string", "required": true },
            "price": { "type": "number", "required": true },
            "quantity": { "type": "number", "required": true, "min": 1 }
          }
        },
        "shipping_address": {
          "type": "object",
          "embedded": true,
          "note": "copy of the address at order time, not a reference",
          "fields": {
            "house_no": { "type": "string" },
            "street_name": { "type": "string" },
            "city": { "type": "string" },
            "state": { "type": "string" },
            "country": { "type": "string" },
            "pincode": { "type": "string" }
          }
        },
        "order_status": {
          "type": "string",
          "enum": ["placed", "confirmed", "packed", "delivered", "cancelled"],
          "default": "placed"
        },
        "payment_status": {
          "type": "string",
          "enum": ["pending", "paid", "failed", "refunded"],
          "default": "pending"
        },
        "total_amount": { "type": "number", "required": true },
        "created_at": { "type": "date", "default": "now" }
      },
      "indexes": [
        { "fields": { "order_no": 1 }, "unique": true },
        { "fields": { "user_id": 1 } },
        { "fields": { "order_status": 1 } },
        { "fields": { "created_at": -1 } }
      ]
    },

    "admins": {
      "description": "Admin account, kept separate from customers",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true, "note": "this is the admin_id" },
        "name": { "type": "string", "required": true },
        "email": { "type": "string", "required": true, "unique": true, "lowercase": true },
        "password_hash": { "type": "string", "required": true },
        "role": { "type": "string", "enum": ["admin"], "default": "admin" }
      },
      "indexes": [{ "fields": { "email": 1 }, "unique": true }]
    },

    "activity_logs": {
      "description": "History of admin actions on products and orders",
      "fields": {
        "_id": { "type": "ObjectId", "primaryKey": true },
        "admin_id": { "type": "ObjectId", "required": true, "ref": "admins._id" },
        "action_on_products": {
          "type": "string",
          "examples": ["created", "updated", "stock_updated", "hidden", "deleted"],
          "note": "empty when the action was on an order"
        },
        "action_on_orders": {
          "type": "string",
          "examples": ["status_changed", "cancelled"],
          "note": "empty when the action was on a product"
        },
        "product_id": { "type": "ObjectId", "ref": "products._id", "note": "optional" },
        "order_id": { "type": "ObjectId", "ref": "orders._id", "note": "optional" },
        "created_at": { "type": "date", "default": "now" }
      },
      "indexes": [
        { "fields": { "admin_id": 1 } },
        { "fields": { "created_at": -1 } },
        { "fields": { "product_id": 1 } },
        { "fields": { "order_id": 1 } }
      ]
    }
  },

  "relationships": [
    { "from": "users", "to": "addresses", "cardinality": "one-to-many", "storedAs": "addresses.user_id" },
    { "from": "users", "to": "carts", "cardinality": "one-to-one", "storedAs": "carts.user_id (unique)" },
    { "from": "users", "to": "orders", "cardinality": "one-to-many", "storedAs": "orders.user_id" },
    { "from": "products", "to": "variants", "cardinality": "one-to-many", "storedAs": "embedded in products.variants" },
    { "from": "carts", "to": "cart items", "cardinality": "one-to-many", "storedAs": "embedded in carts.items" },
    { "from": "orders", "to": "order items", "cardinality": "one-to-many (at least 1)", "storedAs": "embedded in orders.items" },
    { "from": "products", "to": "cart items", "cardinality": "one-to-many", "storedAs": "carts.items.product_id" },
    { "from": "products", "to": "order items", "cardinality": "one-to-many", "storedAs": "orders.items.product_id" },
    { "from": "admins", "to": "activity_logs", "cardinality": "one-to-many", "storedAs": "activity_logs.admin_id" },
    { "from": "products", "to": "activity_logs", "cardinality": "one-to-many (optional)", "storedAs": "activity_logs.product_id" },
    { "from": "orders", "to": "activity_logs", "cardinality": "one-to-many (optional)", "storedAs": "activity_logs.order_id" }
  ]
}

folder structure->
ecommerce/
├── client/                          # React + Vite
│   ├── public/
│   ├── src/
│   │   ├── api/                     # all backend calls
│   │   │   ├── axios.js
│   │   │   ├── auth.api.js
│   │   │   ├── product.api.js
│   │   │   ├── cart.api.js
│   │   │   ├── address.api.js
│   │   │   ├── order.api.js
│   │   │   └── admin.api.js
│   │   ├── assets/
│   │   │   └── icons/               # shirt, t-shirt, jeans, skirt, top, frock
│   │   ├── components/
│   │   │   ├── common/              # Navbar, Footer, Loader, SearchBar
│   │   │   ├── product/             # ProductCard, CategoryIcons, SizeSelector
│   │   │   ├── cart/                # CartItem, CartSummary
│   │   │   └── admin/               # Sidebar, ProductForm, ImageUploader, SalesChart
│   │   ├── context/                 # AuthContext, CartContext
│   │   ├── hooks/                   # useAuth, useCart
│   │   ├── layouts/                 # CustomerLayout, AdminLayout
│   │   ├── pages/
│   │   │   ├── auth/                # Login, Register, AdminLogin
│   │   │   ├── customer/            # Home, Men, Women, SearchResults,
│   │   │   │                        # ProductDetails, Cart, Checkout,
│   │   │   │                        # OrderSuccess, MyOrders, OrderDetails
│   │   │   └── admin/               # Dashboard, Products, AddProduct,
│   │   │                            # EditProduct, Inventory, Orders, OrderDetails
│   │   ├── routes/                  # AppRoutes, ProtectedRoute, AdminRoute
│   │   ├── utils/                   # constants, formatPrice
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── server/                          # Node + Express
│   ├── src/
│   │   ├── config/                  # db.js, env.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   ├── Admin.js
│   │   │   ├── Address.js
│   │   │   ├── Product.js           # includes variants
│   │   │   ├── Cart.js
│   │   │   ├── Order.js
│   │   │   └── ActivityLog.js
│   │   ├── routes/
│   │   │   └── index.js
│   │   ├── controllers/
│   │   │   ├── auth.controller.js
│   │   │   ├── product.controller.js
│   │   │   ├── cart.controller.js
│   │   │   ├── address.controller.js
│   │   │   ├── order.controller.js
│   │   │   └── admin.controller.js
│   │   ├── services/                # business logic
│   │   │   ├── auth.service.js
│   │   │   ├── product.service.js   # CRUD, search, filters
│   │   │   ├── cart.service.js      # stock checks
│   │   │   ├── order.service.js     # place/cancel, update stock
│   │   │   ├── analytics.service.js # last month's sales
│   │   │   └── activityLog.service.js
│   │   ├── middlewares/             # auth, role, upload (multer), validate, error
│   │   ├── validators/              # auth, product, order
│   │   ├── utils/                   # ApiError, asyncHandler, token,
│   │   │                            # escapeRegex, generateOrderNo
│   │   ├── seeds/
│   │   │   └── createAdmin.js       # FR-3
│   │   ├── app.js
│   │   └── server.js
│   ├── uploads/products/            # images (gitignored)
│   ├── .env.example
│   └── package.json
│
├── .gitignore
└── README.md

# Lab 01: E-commerce API Foundation - Guide & Sample Code

**Duration:** 2.5 hours | **Points:** 60  
**Goal:** Build the foundation for your E-commerce backend API

## Lab Overview

**Objective:** Learn Node.js and Express.js fundamentals by building the basic structure for an E-commerce API.

**What You'll Build:** 
- RESTful API server with Express
- Basic product endpoints (in-memory data)
- Error handling middleware
- Input validation
- API documentation

**Learning Style:**
- 📖 **Read** sample code and explanations
- 🧠 **Understand** concepts and best practices
- ✏️ **Complete** tasks in the separate Tasks file
- 🚀 **Test** your API with Postman/curl

---

## Setup (5 minutes)

### Install Node.js

1. Download from [nodejs.org](https://nodejs.org) (LTS version recommended)
2. Verify installation:

```bash
node --version  # Should show v18+ or v20+
npm --version   # Should show v9+ or v10+
```

### Create Project

```bash
mkdir ecommerce-backend
cd ecommerce-backend
npm init -y
```

### Install Dependencies

```bash
npm install express dotenv
npm install --save-dev nodemon
```

**Package explanations:**
- **express** - Web framework for Node.js
- **dotenv** - Load environment variables from .env file
- **nodemon** - Auto-restart server on file changes (development only)

### Project Structure

```
ecommerce-backend/
├── .env
├── .gitignore
├── server.js
├── routes/
│   └── products.js
├── middleware/
│   └── errorHandler.js
├── data/
│   └── products.js
└── package.json
```

### Configure package.json

Add to `scripts` section:
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

---

## Part 1: Basic Express Server (In class practical)

### 📖 Sample Code: Your First Express Server

Express makes it easy to create web servers in Node.js.

**Create `server.js`:**

```javascript
const express = require('express');
require('dotenv').config();

// Create Express application
const app = express();

// Middleware to parse JSON request bodies
app.use(express.json());

// Basic route - Home endpoint
app.get('/', (req, res) => {
    res.json({
        message: 'Welcome to E-commerce API',
        version: '1.0.0',
        endpoints: {
            products: '/api/products',
            health: '/api/health'
        }
    });
});

// Health check endpoint
app.get('/api/health', (req, res) => {
    res.json({
        status: 'OK',
        timestamp: new Date().toISOString(),
        uptime: process.uptime()
    });
});

// Start server
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`🚀 Server running on http://localhost:${PORT}`);
    console.log(`📚 API Documentation: http://localhost:${PORT}/`);
});
```

### 📚 Code Explanation:

**1. `require('express')`** - Import Express module
- Express is a web framework for Node.js
- Makes building APIs much easier than using raw Node.js HTTP module

**2. `const app = express()`** - Create application
- Creates an Express application instance
- This `app` object has methods for routing, middleware, etc.

**3. `app.use(express.json())`** - Middleware for parsing JSON
- Parses incoming JSON request bodies
- Makes `req.body` available in route handlers
- Must be added BEFORE routes

**4. `app.get(path, handler)`** - Define GET route
- `path` - URL path (e.g., '/', '/api/products')
- `handler` - Function that handles the request
- Handler receives `req` (request) and `res` (response)

**5. `res.json(data)`** - Send JSON response
- Automatically sets `Content-Type: application/json`
- Converts JavaScript object to JSON string
- Sends response and closes connection

**6. `app.listen(PORT, callback)`** - Start server
- Binds server to specified port
- Callback runs when server starts successfully

**Key Concepts:**
- 🌐 **REST API** - Representational State Transfer (standard way to build web APIs)
- 🔄 **Request-Response** - Client sends request → Server processes → Server sends response
- 📝 **Middleware** - Functions that execute before route handlers
- 🚪 **Routing** - Mapping URLs to handler functions

**Run the server:**
```bash
npm run dev
```

**Test in browser or with curl:**
```bash
curl http://localhost:3000/
curl http://localhost:3000/api/health
```

---

## Part 2: Working with Data (In class practical)

### 📖 Sample Code: In-Memory Product Data

Before connecting to a database, we'll use in-memory data (JavaScript arrays).

**Create `data/products.js`:**

```javascript
// Sample product data
const products = [
    {
        id: 1,
        name: 'Wireless Mouse',
        description: 'Ergonomic wireless mouse with 6 buttons',
        price: 29.99,
        category: 'Electronics',
        stock: 50,
        image: 'https://via.placeholder.com/300?text=Wireless+Mouse',
        rating: 4.5,
        numReviews: 128
    },
    {
        id: 2,
        name: 'Mechanical Keyboard',
        description: 'RGB backlit mechanical keyboard with blue switches',
        price: 89.99,
        category: 'Electronics',
        stock: 30,
        image: 'https://via.placeholder.com/300?text=Mechanical+Keyboard',
        rating: 4.8,
        numReviews: 256
    },
    {
        id: 3,
        name: 'USB-C Hub',
        description: '7-in-1 USB-C hub with HDMI and SD card reader',
        price: 39.99,
        category: 'Accessories',
        stock: 100,
        image: 'https://via.placeholder.com/300?text=USB-C+Hub',
        rating: 4.3,
        numReviews: 89
    },
    {
        id: 4,
        name: 'Laptop Stand',
        description: 'Adjustable aluminum laptop stand',
        price: 49.99,
        category: 'Accessories',
        stock: 75,
        image: 'https://via.placeholder.com/300?text=Laptop+Stand',
        rating: 4.6,
        numReviews: 172
    },
    {
        id: 5,
        name: 'Webcam HD 1080p',
        description: 'Full HD webcam with built-in microphone',
        price: 69.99,
        category: 'Electronics',
        stock: 45,
        image: 'https://via.placeholder.com/300?text=Webcam',
        rating: 4.4,
        numReviews: 203
    }
];

module.exports = products;
```

### 📚 Code Explanation:

**Product Data Structure:**
```javascript
{
    id: Number,           // Unique identifier
    name: String,         // Product name
    description: String,  // Product description
    price: Number,        // Price in USD
    category: String,     // Product category
    stock: Number,        // Available quantity
    image: String,        // Image URL
    rating: Number,       // Average rating (0-5)
    numReviews: Number    // Number of reviews
}
```

**Why In-Memory First?**
- ✅ Learn API patterns without database complexity
- ✅ Easy to test and debug
- ✅ Fast development
- ⚠️ Data lost on server restart (temporary)
- ⚠️ Not suitable for production

**Next Week:** We'll replace this with MongoDB database!

---

## Part 3: Product API Routes (In class practical)

### 📖 Sample Code: RESTful Product Endpoints

**Create `routes/products.js`:**

```javascript
const express = require('express');
const router = express.Router();
let products = require('../data/products');

// ========== GET /api/products - Get all products ==========
router.get('/', (req, res) => {
    // Extract query parameters
    const { category, minPrice, maxPrice, search } = req.query;
    
    let filteredProducts = [...products];
    
    // Filter by category
    if (category) {
        filteredProducts = filteredProducts.filter(
            p => p.category.toLowerCase() === category.toLowerCase()
        );
    }
    
    // Filter by price range
    if (minPrice) {
        filteredProducts = filteredProducts.filter(
            p => p.price >= parseFloat(minPrice)
        );
    }
    if (maxPrice) {
        filteredProducts = filteredProducts.filter(
            p => p.price <= parseFloat(maxPrice)
        );
    }
    
    // Search in name and description
    if (search) {
        const searchLower = search.toLowerCase();
        filteredProducts = filteredProducts.filter(p =>
            p.name.toLowerCase().includes(searchLower) ||
            p.description.toLowerCase().includes(searchLower)
        );
    }
    
    res.json({
        success: true,
        count: filteredProducts.length,
        data: filteredProducts
    });
});

// ========== GET /api/products/:id - Get single product ==========
router.get('/:id', (req, res) => {
    const product = products.find(p => p.id === parseInt(req.params.id));
    
    if (!product) {
        return res.status(404).json({
            success: false,
            message: 'Product not found'
        });
    }
    
    res.json({
        success: true,
        data: product
    });
});

// ========== POST /api/products - Create new product ==========
router.post('/', (req, res) => {
    const { name, description, price, category, stock, image } = req.body;
    
    // Validation
    if (!name || !price || !category) {
        return res.status(400).json({
            success: false,
            message: 'Please provide name, price, and category'
        });
    }
    
    // Create new product
    const newProduct = {
        id: products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1,
        name,
        description: description || '',
        price: parseFloat(price),
        category,
        stock: stock || 0,
        image: image || 'https://via.placeholder.com/300?text=Product',
        rating: 0,
        numReviews: 0
    };
    
    products.push(newProduct);
    
    res.status(201).json({
        success: true,
        message: 'Product created successfully',
        data: newProduct
    });
});

// ========== PUT /api/products/:id - Update product ==========
router.put('/:id', (req, res) => {
    const productIndex = products.findIndex(p => p.id === parseInt(req.params.id));
    
    if (productIndex === -1) {
        return res.status(404).json({
            success: false,
            message: 'Product not found'
        });
    }
    
    // Update product (keep existing values if not provided)
    products[productIndex] = {
        ...products[productIndex],
        ...req.body,
        id: products[productIndex].id // Don't allow ID change
    };
    
    res.json({
        success: true,
        message: 'Product updated successfully',
        data: products[productIndex]
    });
});

// ========== DELETE /api/products/:id - Delete product ==========
router.delete('/:id', (req, res) => {
    const productIndex = products.findIndex(p => p.id === parseInt(req.params.id));
    
    if (productIndex === -1) {
        return res.status(404).json({
            success: false,
            message: 'Product not found'
        });
    }
    
    const deletedProduct = products.splice(productIndex, 1)[0];
    
    res.json({
        success: true,
        message: 'Product deleted successfully',
        data: deletedProduct
    });
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const express = require('express');
require('dotenv').config();

const app = express();

// Middleware
app.use(express.json());

// Routes
const productRoutes = require('./routes/products');
app.use('/api/products', productRoutes);

// Home route
app.get('/', (req, res) => {
    res.json({
        message: 'E-commerce API',
        version: '1.0.0',
        endpoints: {
            getAllProducts: 'GET /api/products',
            getProduct: 'GET /api/products/:id',
            createProduct: 'POST /api/products',
            updateProduct: 'PUT /api/products/:id',
            deleteProduct: 'DELETE /api/products/:id',
            filterProducts: 'GET /api/products?category=Electronics&minPrice=20&maxPrice=100',
            searchProducts: 'GET /api/products?search=mouse'
        }
    });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`🚀 Server running on http://localhost:${PORT}`);
});
```

### 📚 Code Explanation:

**RESTful API Patterns:**

| Method | Endpoint | Description | Status Code |
|--------|----------|-------------|-------------|
| GET | /api/products | Get all products | 200 |
| GET | /api/products/:id | Get single product | 200 or 404 |
| POST | /api/products | Create product | 201 |
| PUT | /api/products/:id | Update product | 200 or 404 |
| DELETE | /api/products/:id | Delete product | 200 or 404 |

**HTTP Status Codes:**
- `200` - OK (success)
- `201` - Created (resource created successfully)
- `400` - Bad Request (invalid input)
- `404` - Not Found (resource doesn't exist)
- `500` - Internal Server Error (server error)

**Query Parameters:**
```javascript
// URL: /api/products?category=Electronics&minPrice=20
const { category, minPrice } = req.query;
// category = 'Electronics'
// minPrice = '20'
```

**Route Parameters:**
```javascript
// URL: /api/products/5
const { id } = req.params;
// id = '5' (always string!)
```

**Request Body:**
```javascript
// POST /api/products
// Body: { "name": "Mouse", "price": 29.99 }
const { name, price } = req.body;
```

**Array Methods Used:**
- `.find()` - Find first matching element
- `.filter()` - Get all matching elements
- `.findIndex()` - Get index of first match
- `.splice()` - Remove element at index
- `.push()` - Add element to end

---

## Part 4: Error Handling (In class practical)

### 📖 Sample Code: Error Handling Middleware

**Create `middleware/errorHandler.js`:**

```javascript
// Error handling middleware
const errorHandler = (err, req, res, next) => {
    console.error('Error:', err.message);
    console.error('Stack:', err.stack);
    
    // Default to 500 Internal Server Error
    const statusCode = err.statusCode || 500;
    
    res.status(statusCode).json({
        success: false,
        message: err.message || 'Internal Server Error',
        ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    });
};

// 404 Not Found handler
const notFound = (req, res, next) => {
    const error = new Error(`Not Found - ${req.originalUrl}`);
    error.statusCode = 404;
    next(error);
};

module.exports = { errorHandler, notFound };
```

**Update `server.js` to use error handlers:**

```javascript
const express = require('express');
require('dotenv').config();
const { errorHandler, notFound } = require('./middleware/errorHandler');

const app = express();

// Middleware
app.use(express.json());

// Routes
const productRoutes = require('./routes/products');
app.use('/api/products', productRoutes);

// Home route
app.get('/', (req, res) => {
    res.json({
        message: 'E-commerce API',
        version: '1.0.0'
    });
});

// Error Handlers (must be LAST!)
app.use(notFound);
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`🚀 Server running on http://localhost:${PORT}`);
});
```

### 📚 Code Explanation:

**Error Handler Middleware:**
```javascript
const errorHandler = (err, req, res, next) => {
    // Has 4 parameters (err first) - Express recognizes as error handler
    // Runs when next(error) is called or when error thrown
}
```

**404 Handler:**
```javascript
app.use(notFound);
// Catches all unmatched routes
// Must be AFTER all other routes
// BEFORE error handler
```

**Using Error Handler in Routes:**
```javascript
router.get('/:id', (req, res, next) => {
    try {
        const product = products.find(p => p.id === parseInt(req.params.id));
        if (!product) {
            const error = new Error('Product not found');
            error.statusCode = 404;
            throw error; // Will be caught by errorHandler
        }
        res.json({ success: true, data: product });
    } catch (error) {
        next(error); // Pass to error handler
    }
});
```

**Middleware Order Matters:**
```javascript
1. app.use(express.json())        // Parse JSON
2. app.use('/api/products', ...)  // Routes
3. app.use(notFound)               // 404 handler
4. app.use(errorHandler)           // Error handler
```

---

## Part 5: Input Validation (In class practical)

### 📖 Sample Code: Validation Functions

**Create `utils/validation.js`:**

```javascript
// Validation helper functions

const validateProduct = (data) => {
    const errors = [];
    
    // Required fields
    if (!data.name || data.name.trim() === '') {
        errors.push('Name is required');
    }
    
    if (!data.price) {
        errors.push('Price is required');
    } else if (isNaN(data.price) || data.price <= 0) {
        errors.push('Price must be a positive number');
    }
    
    if (!data.category || data.category.trim() === '') {
        errors.push('Category is required');
    }
    
    // Optional field validation
    if (data.stock !== undefined) {
        if (isNaN(data.stock) || data.stock < 0) {
            errors.push('Stock must be a non-negative number');
        }
    }
    
    if (data.name && data.name.length < 3) {
        errors.push('Name must be at least 3 characters long');
    }
    
    if (data.name && data.name.length > 100) {
        errors.push('Name must not exceed 100 characters');
    }
    
    if (data.description && data.description.length > 500) {
        errors.push('Description must not exceed 500 characters');
    }
    
    return {
        isValid: errors.length === 0,
        errors
    };
};

const validateQueryParams = (query) => {
    const errors = [];
    
    if (query.minPrice && isNaN(query.minPrice)) {
        errors.push('minPrice must be a number');
    }
    
    if (query.maxPrice && isNaN(query.maxPrice)) {
        errors.push('maxPrice must be a number');
    }
    
    if (query.minPrice && query.maxPrice && 
        parseFloat(query.minPrice) > parseFloat(query.maxPrice)) {
        errors.push('minPrice cannot be greater than maxPrice');
    }
    
    return {
        isValid: errors.length === 0,
        errors
    };
};

module.exports = {
    validateProduct,
    validateQueryParams
};
```

**Update `routes/products.js` to use validation:**

```javascript
const { validateProduct, validateQueryParams } = require('../utils/validation');

// POST endpoint with validation
router.post('/', (req, res) => {
    // Validate input
    const validation = validateProduct(req.body);
    
    if (!validation.isValid) {
        return res.status(400).json({
            success: false,
            message: 'Validation failed',
            errors: validation.errors
        });
    }
    
    // Create product (validation passed)
    const newProduct = {
        id: products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1,
        name: req.body.name.trim(),
        description: req.body.description?.trim() || '',
        price: parseFloat(req.body.price),
        category: req.body.category.trim(),
        stock: req.body.stock || 0,
        image: req.body.image || 'https://via.placeholder.com/300',
        rating: 0,
        numReviews: 0
    };
    
    products.push(newProduct);
    
    res.status(201).json({
        success: true,
        message: 'Product created successfully',
        data: newProduct
    });
});

// GET with query validation
router.get('/', (req, res) => {
    // Validate query parameters
    const validation = validateQueryParams(req.query);
    
    if (!validation.isValid) {
        return res.status(400).json({
            success: false,
            message: 'Invalid query parameters',
            errors: validation.errors
        });
    }
    
    // Filter products...
    let filteredProducts = [...products];
    
    // ... rest of filtering logic
    
    res.json({
        success: true,
        count: filteredProducts.length,
        data: filteredProducts
    });
});
```

### 📚 Code Explanation:

**Why Validation Matters:**
- ✅ Prevent bad data from entering system
- ✅ Give user clear error messages
- ✅ Prevent crashes from unexpected input
- ✅ Maintain data integrity

**Validation Patterns:**
```javascript
// Check required field
if (!data.name) {
    errors.push('Name is required');
}

// Check type and range
if (isNaN(data.price) || data.price <= 0) {
    errors.push('Price must be positive');
}

// Check length
if (data.name.length < 3) {
    errors.push('Name too short');
}
```

---

## Testing Your API

### Using curl

```bash
# Get all products
curl http://localhost:3000/api/products

# Get single product
curl http://localhost:3000/api/products/1

# Filter products
curl "http://localhost:3000/api/products?category=Electronics&minPrice=30"

# Search products
curl "http://localhost:3000/api/products?search=mouse"

# Create product
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "New Product",
    "description": "Product description",
    "price": 49.99,
    "category": "Electronics",
    "stock": 20
  }'

# Update product
curl -X PUT http://localhost:3000/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{"price": 24.99}'

# Delete product
curl -X DELETE http://localhost:3000/api/products/1
```

### Using Postman

1. **Install Postman** from postman.com
2. **Create Collection** named "E-commerce API"
3. **Add Requests:**
   - GET All Products
   - GET Product by ID
   - POST Create Product
   - PUT Update Product
   - DELETE Delete Product

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Forgetting express.json()

```javascript
// WRONG - req.body will be undefined
app.use('/api/products', productRoutes);

// RIGHT - Must parse JSON first
app.use(express.json());
app.use('/api/products', productRoutes);
```

### ❌ Mistake 2: Wrong Status Codes

```javascript
// WRONG - 200 for not found
if (!product) {
    return res.json({ message: 'Not found' });
}

// RIGHT - 404 status
if (!product) {
    return res.status(404).json({ message: 'Not found' });
}
```

### ❌ Mistake 3: Not Returning After res.send()

```javascript
// WRONG - code continues after response
if (!product) {
    res.status(404).json({ message: 'Not found' });
    // Code continues, might send another response!
}
res.json(product);

// RIGHT - return to stop execution
if (!product) {
    return res.status(404).json({ message: 'Not found' });
}
res.json(product);
```

### ❌ Mistake 4: Comparing String to Number

```javascript
// WRONG - req.params.id is always string!
const product = products.find(p => p.id === req.params.id);

// RIGHT - convert to number
const product = products.find(p => p.id === parseInt(req.params.id));
```

---

## Quick Reference

### Express Basics

```javascript
// Create app
const app = express();

// Middleware
app.use(express.json());
app.use('/api/products', productRoutes);

// Routes
app.get('/path', (req, res) => {});
app.post('/path', (req, res) => {});
app.put('/path', (req, res) => {});
app.delete('/path', (req, res) => {});

// Send responses
res.json({ data: 'value' });
res.status(404).json({ message: 'Not found' });

// Access data
req.params.id      // URL parameters
req.query.category // Query string
req.body.name      // Request body

// Start server
app.listen(3000, () => console.log('Server started'));
```

### HTTP Status Codes

```javascript
200 - OK
201 - Created
400 - Bad Request
404 - Not Found
500 - Internal Server Error
```

---

## Resources

- **Express Docs:** https://expressjs.com/
- **HTTP Status Codes:** https://httpstatuses.com/
- **REST API Best Practices:** https://restfulapi.net/
- **Postman:** https://www.postman.com/

---

*End of Guide & Sample Code - Now complete the Tasks in the separate file!*
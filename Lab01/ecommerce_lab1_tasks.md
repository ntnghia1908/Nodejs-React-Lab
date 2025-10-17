# Lab 01: E-commerce API Foundation - Tasks & Assignments

**Duration:** 2.5 hours | **Points:** 60

---

## ⚠️ Before You Start

**Required:**
1. ✅ Read the **Lab 01 Guide & Sample Code** document first
2. ✅ Complete all sample code exercises
3. ✅ Test sample endpoints with Postman/curl
4. ✅ Understand REST API concepts

**Setup:**
```bash
mkdir ecommerce-backend
cd ecommerce-backend
npm init -y
npm install express dotenv
npm install --save-dev nodemon
```

---

## ✏️ Task 1: Complete Product API with Categories (20 points)

### 🎯 Real-World Application
Every e-commerce site (Amazon, eBay, Shopify) organizes products into categories. This helps customers find what they need quickly. In this task, you'll build a category system - the foundation of product organization used by all major e-commerce platforms!

### Requirements

**1. Extend Product Data** (`data/products.js`):

Add **at least 15 products** across these categories:
- Electronics (5+ products)
- Clothing (5+ products)
- Home & Garden (3+ products)
- Sports (2+ products)

Each product must have:
```javascript
{
    id: Number,
    name: String,
    description: String (at least 20 characters),
    price: Number (between 10 and 1000),
    category: String,
    stock: Number (0-200),
    image: String (URL),
    rating: Number (0-5, one decimal),
    numReviews: Number,
    brand: String (NEW!),
    features: Array of Strings (NEW! at least 3 features)
}
```

**Example:**
```javascript
{
    id: 6,
    name: 'Running Shoes Pro',
    description: 'Professional running shoes with advanced cushioning technology',
    price: 129.99,
    category: 'Sports',
    stock: 45,
    image: 'https://via.placeholder.com/300?text=Running+Shoes',
    rating: 4.7,
    numReviews: 342,
    brand: 'Nike',
    features: ['Breathable mesh', 'Shock absorption', 'Lightweight design']
}
```

**2. Create Categories Endpoint** (`routes/categories.js`):

**GET `/api/categories`** - Get all categories with product count
```javascript
// Response:
{
    "success": true,
    "count": 4,
    "data": [
        {
            "name": "Electronics",
            "slug": "electronics",
            "productCount": 5
        },
        {
            "name": "Clothing",
            "slug": "clothing",
            "productCount": 5
        }
    ]
}
```

**GET `/api/categories/:slug`** - Get category details with products
```javascript
// Response:
{
    "success": true,
    "data": {
        "name": "Electronics",
        "slug": "electronics",
        "productCount": 5,
        "products": [...]
    }
}
```

**3. Enhance Product Endpoints**:

**GET `/api/products`** - Add these query filters:
- `category` - Filter by category
- `brand` - Filter by brand
- `minPrice` & `maxPrice` - Price range
- `minRating` - Minimum rating
- `inStock` - Only show in-stock items (true/false)
- `search` - Search in name, description, brand
- `sort` - Sort by: price, rating, name (default: -price means descending)
- `limit` - Number of products per page (default: 10)
- `page` - Page number (default: 1)

**Example Requests:**
```bash
# Get Electronics under $100
GET /api/products?category=Electronics&maxPrice=100

# Search for "shoes" in Sports category
GET /api/products?category=Sports&search=shoes

# Get products with rating >= 4.5
GET /api/products?minRating=4.5

# Get in-stock items, sorted by price (low to high)
GET /api/products?inStock=true&sort=price

# Pagination: page 2, 5 items per page
GET /api/products?page=2&limit=5
```

**Response Format:**
```json
{
    "success": true,
    "count": 15,
    "page": 1,
    "pages": 2,
    "limit": 10,
    "data": [...]
}
```

**4. Add Product Statistics Endpoint**:

**GET `/api/products/stats`** - Get statistics
```javascript
// Response:
{
    "success": true,
    "data": {
        "totalProducts": 15,
        "averagePrice": 67.89,
        "totalValue": 1018.35,
        "categoryBreakdown": [
            { "category": "Electronics", "count": 5, "averagePrice": 89.99 },
            { "category": "Clothing", "count": 5, "averagePrice": 45.50 }
        ],
        "priceRange": {
            "min": 19.99,
            "max": 299.99
        }
    }
}
```

### Starter Code

**`routes/categories.js`:**
```javascript
const express = require('express');
const router = express.Router();
const products = require('../data/products');

// TODO: GET /api/categories - Get all categories
router.get('/', (req, res) => {
    // Extract unique categories from products
    // Count products per category
    // Return array of category objects
});

// TODO: GET /api/categories/:slug - Get category with products
router.get('/:slug', (req, res) => {
    // Find products in this category
    // Return 404 if category not found
    // Return category details with products
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const categoryRoutes = require('./routes/categories');
app.use('/api/categories', categoryRoutes);
```

### Hints

**Get unique categories:**
```javascript
const categories = [...new Set(products.map(p => p.category))];
```

**Count products per category:**
```javascript
const productCount = products.filter(p => p.category === categoryName).length;
```

**Create slug from name:**
```javascript
const slug = name.toLowerCase().replace(/\s+/g, '-');
```

**Sort products:**
```javascript
// Ascending
products.sort((a, b) => a.price - b.price);

// Descending
products.sort((a, b) => b.price - a.price);

// By name
products.sort((a, b) => a.name.localeCompare(b.name));
```

**Pagination:**
```javascript
const page = parseInt(req.query.page) || 1;
const limit = parseInt(req.query.limit) || 10;
const startIndex = (page - 1) * limit;
const endIndex = page * limit;

const paginatedProducts = filteredProducts.slice(startIndex, endIndex);
const totalPages = Math.ceil(filteredProducts.length / limit);
```

**Calculate statistics:**
```javascript
const totalProducts = products.length;
const averagePrice = products.reduce((sum, p) => sum + p.price, 0) / totalProducts;
const minPrice = Math.min(...products.map(p => p.price));
const maxPrice = Math.max(...products.map(p => p.price));
```

### Testing

**Get all categories:**
```bash
curl http://localhost:3000/api/categories
```

**Get Electronics category:**
```bash
curl http://localhost:3000/api/categories/electronics
```

**Filter products:**
```bash
curl "http://localhost:3000/api/products?category=Electronics&maxPrice=100&inStock=true"
```

**Search and sort:**
```bash
curl "http://localhost:3000/api/products?search=pro&sort=price"
```

**Get statistics:**
```bash
curl http://localhost:3000/api/products/stats
```

### Expected Behavior
- ✓ At least 15 products with complete data
- ✓ Categories endpoint returns all unique categories
- ✓ Can get products by category
- ✓ All filters work correctly (category, brand, price, rating, stock)
- ✓ Search works in name, description, and brand
- ✓ Sorting works (price, rating, name)
- ✓ Pagination works correctly
- ✓ Statistics are calculated accurately
- ✓ Returns 404 for non-existent categories

---

## ✏️ Task 2: Featured Products & Recommendations (15 points)

### 🎯 Real-World Application
Amazon shows "Featured Products", "Best Sellers", and "You may also like". Netflix recommends movies based on what you watched. In this task, you'll build product recommendation features that drive sales and improve user experience - just like the big e-commerce sites!

### Requirements

**1. Add `featured` field to products:**

Mark 5 products as featured in your `data/products.js`:
```javascript
{
    id: 1,
    name: 'Premium Product',
    // ... other fields
    featured: true
}
```

**2. Create Featured Products Endpoints:**

**GET `/api/products/featured`** - Get featured products
```javascript
// Response: Array of featured products (max 5)
{
    "success": true,
    "count": 5,
    "data": [...]
}
```

**GET `/api/products/top-rated`** - Get top rated products
```javascript
// Query params: limit (default: 5)
// Response: Products sorted by rating (highest first)
{
    "success": true,
    "data": [...]
}
```

**GET `/api/products/best-sellers`** - Get best sellers
```javascript
// Query params: limit (default: 5)
// Response: Products sorted by numReviews (highest first)
{
    "success": true,
    "data": [...]
}
```

**GET `/api/products/:id/related`** - Get related products
```javascript
// Response: Products in same category (exclude current product)
// Max 4 products
{
    "success": true,
    "count": 4,
    "data": [...]
}
```

**3. Add Trending Products Logic:**

Create logic to determine "trending" products based on:
- High rating (>= 4.5)
- Many reviews (>= 100)
- In stock

**GET `/api/products/trending`** - Get trending products
```javascript
// Response: Products matching trending criteria (max 8)
{
    "success": true,
    "data": [...]
}
```

### Starter Code

```javascript
// In routes/products.js

// GET /api/products/featured
router.get('/featured', (req, res) => {
    // TODO: Filter products where featured === true
    // TODO: Limit to 5 products
});

// GET /api/products/top-rated
router.get('/top-rated', (req, res) => {
    const limit = parseInt(req.query.limit) || 5;
    // TODO: Sort by rating (highest first)
    // TODO: Limit results
});

// GET /api/products/best-sellers
router.get('/best-sellers', (req, res) => {
    const limit = parseInt(req.query.limit) || 5;
    // TODO: Sort by numReviews (highest first)
    // TODO: Limit results
});

// GET /api/products/trending
router.get('/trending', (req, res) => {
    // TODO: Filter products with rating >= 4.5 AND numReviews >= 100 AND stock > 0
    // TODO: Limit to 8 products
});

// GET /api/products/:id/related
router.get('/:id/related', (req, res) => {
    const productId = parseInt(req.params.id);
    // TODO: Find the product
    // TODO: Find products in same category
    // TODO: Exclude current product
    // TODO: Limit to 4 products
});
```

### Hints

**Filter featured products:**
```javascript
const featured = products.filter(p => p.featured === true).slice(0, 5);
```

**Sort by rating:**
```javascript
const topRated = [...products]
    .sort((a, b) => b.rating - a.rating)
    .slice(0, limit);
```

**Trending criteria:**
```javascript
const trending = products.filter(p => 
    p.rating >= 4.5 && 
    p.numReviews >= 100 && 
    p.stock > 0
).slice(0, 8);
```

**Related products:**
```javascript
const product = products.find(p => p.id === productId);
const related = products
    .filter(p => p.category === product.category && p.id !== productId)
    .slice(0, 4);
```

### Testing

```bash
# Featured products
curl http://localhost:3000/api/products/featured

# Top 3 rated
curl "http://localhost:3000/api/products/top-rated?limit=3"

# Best sellers
curl http://localhost:3000/api/products/best-sellers

# Trending products
curl http://localhost:3000/api/products/trending

# Related products
curl http://localhost:3000/api/products/5/related
```

### Expected Behavior
- ✓ Featured endpoint returns max 5 featured products
- ✓ Top-rated returns products sorted by rating
- ✓ Best-sellers returns products sorted by reviews
- ✓ Trending returns products meeting all criteria
- ✓ Related products are from same category
- ✓ Related products exclude the current product
- ✓ All endpoints handle empty results gracefully

---

## ✏️ Task 3: Advanced Validation & Error Handling (15 points)

### 🎯 Real-World Application
When users submit forms on Shopify or WooCommerce, the site validates input and shows clear error messages. This prevents bad data and helps users fix mistakes. In this task, you'll implement professional validation and error handling used by production e-commerce sites!

### Requirements

**1. Create Comprehensive Validation** (`utils/validation.js`):

**Validation Rules:**
- `name`: Required, 3-100 characters, no special characters except spaces and hyphens
- `description`: Required, 20-500 characters
- `price`: Required, number, 0.01-10000
- `category`: Required, must be valid category
- `stock`: Optional, integer, 0-1000
- `brand`: Required, 2-50 characters
- `features`: Optional, array, 1-10 items, each 5-100 characters
- `image`: Optional, valid URL format

**2. Create Validation Middleware** (`middleware/validateProduct.js`):

```javascript
const validateProduct = (req, res, next) => {
    // Validate product data
    // If invalid, return 400 with errors
    // If valid, call next()
};

const validateProductUpdate = (req, res, next) => {
    // Similar but all fields optional
    // Validate only provided fields
};

module.exports = { validateProduct, validateProductUpdate };
```

**3. Enhanced Error Responses:**

**Validation Error Format:**
```json
{
    "success": false,
    "message": "Validation failed",
    "errors": [
        {
            "field": "price",
            "message": "Price must be between 0.01 and 10000"
        },
        {
            "field": "description",
            "message": "Description must be at least 20 characters"
        }
    ]
}
```

**4. Update Routes to Use Validation:**

```javascript
const { validateProduct, validateProductUpdate } = require('../middleware/validateProduct');

router.post('/', validateProduct, (req, res) => {
    // Create product (validation already passed)
});

router.put('/:id', validateProductUpdate, (req, res) => {
    // Update product (validation already passed)
});
```

**5. Add Custom Error Classes** (`utils/errors.js`):

```javascript
class ValidationError extends Error {
    constructor(message, errors) {
        super(message);
        this.name = 'ValidationError';
        this.statusCode = 400;
        this.errors = errors;
    }
}

class NotFoundError extends Error {
    constructor(message) {
        super(message);
        this.name = 'NotFoundError';
        this.statusCode = 404;
    }
}

module.exports = { ValidationError, NotFoundError };
```

**6. Enhanced Error Handler:**

Update `middleware/errorHandler.js` to handle different error types:
```javascript
const errorHandler = (err, req, res, next) => {
    console.error(err);
    
    // Validation Error
    if (err.name === 'ValidationError') {
        return res.status(400).json({
            success: false,
            message: err.message,
            errors: err.errors
        });
    }
    
    // Not Found Error
    if (err.name === 'NotFoundError') {
        return res.status(404).json({
            success: false,
            message: err.message
        });
    }
    
    // Default Server Error
    res.status(err.statusCode || 500).json({
        success: false,
        message: err.message || 'Internal Server Error',
        ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    });
};
```

### Starter Code

**`utils/validation.js`:**
```javascript
const validateProductData = (data, isUpdate = false) => {
    const errors = [];
    
    // Name validation
    if (!isUpdate || data.name !== undefined) {
        if (!data.name || data.name.trim() === '') {
            errors.push({ field: 'name', message: 'Name is required' });
        } else if (data.name.length < 3 || data.name.length > 100) {
            errors.push({ field: 'name', message: 'Name must be 3-100 characters' });
        } else if (!/^[a-zA-Z0-9\s\-]+$/.test(data.name)) {
            errors.push({ field: 'name', message: 'Name contains invalid characters' });
        }
    }
    
    // TODO: Add validation for other fields
    // - description (20-500 chars)
    // - price (0.01-10000)
    // - category (must exist in valid categories)
    // - brand (2-50 chars)
    // - stock (0-1000, integer)
    // - features (array, 1-10 items)
    
    return {
        isValid: errors.length === 0,
        errors
    };
};

// Valid categories list
const VALID_CATEGORIES = ['Electronics', 'Clothing', 'Home & Garden', 'Sports'];

const isValidCategory = (category) => {
    return VALID_CATEGORIES.includes(category);
};

const isValidUrl = (url) => {
    try {
        new URL(url);
        return true;
    } catch {
        return false;
    }
};

module.exports = {
    validateProductData,
    isValidCategory,
    isValidUrl,
    VALID_CATEGORIES
};
```

**`middleware/validateProduct.js`:**
```javascript
const { validateProductData } = require('../utils/validation');
const { ValidationError } = require('../utils/errors');

const validateProduct = (req, res, next) => {
    const validation = validateProductData(req.body, false);
    
    if (!validation.isValid) {
        throw new ValidationError('Validation failed', validation.errors);
    }
    
    next();
};

const validateProductUpdate = (req, res, next) => {
    // TODO: Validate update (all fields optional)
    // Only validate fields that are provided
};

module.exports = { validateProduct, validateProductUpdate };
```

### Testing

**Test validation errors:**
```bash
# Missing required fields
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{"name": "AB"}'

# Expected: 400 with validation errors

# Invalid price
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Product",
    "description": "This is a test product description that is long enough",
    "price": -10,
    "category": "Electronics",
    "brand": "TestBrand"
  }'

# Expected: 400 with price validation error

# Valid product
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Valid Product",
    "description": "This is a valid product description with enough characters",
    "price": 49.99,
    "category": "Electronics",
    "brand": "ValidBrand",
    "stock": 100,
    "features": ["Feature 1", "Feature 2", "Feature 3"]
  }'

# Expected: 201 with created product
```

### Expected Behavior
- ✓ All validation rules enforced
- ✓ Clear error messages for each field
- ✓ Multiple validation errors returned together
- ✓ Valid data passes validation
- ✓ Update validation allows partial updates
- ✓ Custom error classes work correctly
- ✓ Error handler returns proper status codes

---

## ✏️ Task 4: API Documentation & Testing Suite (10 points)

### 🎯 Real-World Application
Every professional API (Stripe, Twilio, GitHub) has great documentation. This helps developers integrate quickly. In this task, you'll create API documentation - an essential skill for backend developers!

### Requirements

**1. Create API Documentation Endpoint:**

**GET `/api/docs`** - Return comprehensive API documentation
```javascript
{
    "name": "E-commerce API",
    "version": "1.0.0",
    "description": "RESTful API for e-commerce platform",
    "baseUrl": "http://localhost:3000",
    "endpoints": {
        "products": {
            "getAll": {
                "method": "GET",
                "path": "/api/products",
                "description": "Get all products with optional filters",
                "queryParams": {
                    "category": "string - Filter by category",
                    "brand": "string - Filter by brand",
                    "minPrice": "number - Minimum price",
                    "maxPrice": "number - Maximum price",
                    "search": "string - Search term",
                    "sort": "string - Sort by field",
                    "page": "number - Page number",
                    "limit": "number - Items per page"
                },
                "example": "/api/products?category=Electronics&maxPrice=100"
            },
            // ... more endpoints
        },
        "categories": {
            // ... category endpoints
        }
    }
}
```

**2. Create Postman Collection:**

Export a Postman collection with:
- All endpoints documented
- Example requests for each endpoint
- Environment variables (baseUrl, port)
- Organized in folders (Products, Categories, etc.)

Save as `postman_collection.json` in project root.

**3. Create Test Suite** (`tests/api.test.md`):

Document manual test cases:
```markdown
# API Test Cases

## Products

### Test Case 1: Get All Products
**Endpoint:** GET /api/products
**Expected:** 200 status, array of products
**Test Steps:**
1. Send GET request to /api/products
2. Verify response status is 200
3. Verify response has success: true
4. Verify data is an array
5. Verify first product has required fields

### Test Case 2: Filter by Category
...
```

Include at least 15 test cases covering:
- Happy paths (successful requests)
- Edge cases (empty results, boundaries)
- Error cases (invalid input, not found)

**4. Create README.md:**

```markdown
# E-commerce Backend API

## Description
RESTful API for e-commerce platform built with Node.js and Express.

## Features
- Product catalog with categories
- Advanced filtering and search
- Product recommendations
- Comprehensive validation
- Error handling

## Installation
\`\`\`bash
npm install
\`\`\`

## Usage
\`\`\`bash
npm run dev
\`\`\`

## API Documentation
Visit http://localhost:3000/api/docs

## Endpoints
### Products
- GET /api/products - Get all products
- GET /api/products/:id - Get single product
...

## Examples
\`\`\`bash
# Get all products
curl http://localhost:3000/api/products

# Filter by category
curl http://localhost:3000/api/products?category=Electronics
\`\`\`

## Testing
See tests/api.test.md for manual test cases

## Technologies
- Node.js
- Express.js
```

### Testing

```bash
# Access documentation
curl http://localhost:3000/api/docs

# Should return formatted JSON documentation
```

### Expected Behavior
- ✓ `/api/docs` returns complete API documentation
- ✓ All endpoints documented with examples
- ✓ Postman collection includes all endpoints
- ✓ Test suite covers major scenarios
- ✓ README is clear and professional
- ✓ Examples are accurate and working

---

## Bonus Tasks (+10 points)

### Bonus 1: Rate Limiting (+5 points)

Implement simple rate limiting:
- Max 100 requests per 15 minutes per IP
- Return 429 Too Many Requests when exceeded
- Include headers: X-RateLimit-Limit, X-RateLimit-Remaining

### Bonus 2: Response Caching (+5 points)

Implement in-memory caching:
- Cache GET /api/products for 60 seconds
- Clear cache when products are created/updated/deleted
- Add X-Cache header (HIT or MISS)

---

## Submission Requirements (60 points)

### Tasks (50 points)
- ☐ Task 1: Complete Product API with Categories (20 points) - **REQUIRED**
- ☐ Task 2: Featured Products & Recommendations (15 points) - **REQUIRED**
- ☐ Task 3: Advanced Validation & Error Handling (15 points)
- ☐ Task 4: API Documentation & Testing Suite (10 points)

### Code Quality (10 points)
- ☐ Code is clean and well-organized (3 points)
- ☐ All endpoints work correctly (4 points)
- ☐ Error handling is comprehensive (3 points)

### Bonus (+10 points)
- ☐ Rate limiting implemented (5 points)
- ☐ Response caching implemented (5 points)

---

## Testing Checklist

Before submitting:

### Product Endpoints
- [ ] GET /api/products returns all products
- [ ] GET /api/products?category=Electronics filters correctly
- [ ] GET /api/products?search=mouse searches correctly
- [ ] GET /api/products with pagination works
- [ ] GET /api/products/:id returns single product
- [ ] GET /api/products/:id returns 404 for invalid ID
- [ ] POST /api/products creates product
- [ ] POST /api/products validates required fields
- [ ] PUT /api/products/:id updates product
- [ ] DELETE /api/products/:id deletes product
- [ ] GET /api/products/stats returns statistics

### Category Endpoints
- [ ] GET /api/categories returns all categories
- [ ] GET /api/categories/:slug returns category products
- [ ] Returns 404 for invalid category

### Featured/Recommendations
- [ ] GET /api/products/featured returns featured products
- [ ] GET /api/products/top-rated returns top rated
- [ ] GET /api/products/best-sellers returns best sellers
- [ ] GET /api/products/trending returns trending products
- [ ] GET /api/products/:id/related returns related products

### Validation
- [ ] Validation catches all invalid inputs
- [ ] Error messages are clear and helpful
- [ ] Multiple errors returned together
- [ ] Valid data passes validation

### General
- [ ] Server starts without errors
- [ ] All responses use correct status codes
- [ ] All responses have consistent format
- [ ] README is complete and accurate

---

## Submission Format

**Submit a ZIP file containing:**
```
ecommerce-backend/
├── data/
│   └── products.js (15+ products)
├── routes/
│   ├── products.js
│   └── categories.js
├── middleware/
│   ├── errorHandler.js
│   └── validateProduct.js
├── utils/
│   ├── validation.js
│   └── errors.js
├── tests/
│   └── api.test.md
├── .env.example (NOT .env!)
├── .gitignore
├── server.js
├── package.json
├── README.md
├── postman_collection.json
└── SUBMISSION.md (your notes)
```

**SUBMISSION.md should include:**
- Your name and student ID
- Completed tasks checklist
- Bonus features implemented
- Known issues or limitations
- Time spent on lab
- Any additional notes

---

## Grading Rubric

### Task 1 (20 points)
- Product data (15+ products, all fields) - 5 pts
- Category endpoints - 5 pts
- Enhanced product filters - 5 pts
- Pagination and sorting - 3 pts
- Statistics endpoint - 2 pts

### Task 2 (15 points)
- Featured products - 3 pts
- Top-rated endpoint - 3 pts
- Best-sellers endpoint - 3 pts
- Trending products - 3 pts
- Related products - 3 pts

### Task 3 (15 points)
- Comprehensive validation rules - 5 pts
- Validation middleware - 4 pts
- Custom error classes - 3 pts
- Enhanced error handler - 3 pts

### Task 4 (10 points)
- API documentation endpoint - 3 pts
- Postman collection - 3 pts
- Test suite documentation - 2 pts
- README.md - 2 pts

### Code Quality (10 points)
- Clean code structure - 3 pts
- All endpoints functional - 4 pts
- Error handling - 3 pts

---

## Common Issues & Solutions

### Issue 1: Port already in use
**Problem:** Error: listen EADDRINUSE :::3000
**Solution:** Kill process on port 3000 or use different port

### Issue 2: Cannot POST/GET
**Problem:** 404 on valid endpoint
**Solution:** Check route is registered in server.js

### Issue 3: req.body is undefined
**Problem:** POST/PUT data not available
**Solution:** Add app.use(express.json()) before routes

### Issue 4: Validation not working
**Problem:** Invalid data passes through
**Solution:** Check middleware order, must be before route handler

---

## Getting Help

- 🤖 Ask AI: "How do I implement pagination in Express?" or "How to validate arrays in JavaScript?"
- 💬 Ask classmates
- 👨‍🏫 Ask instructor
- 📖 Refer to Guide & Sample Code

---

## Next Week Preview

**Lab 2: Product Catalog Database**
- Connect to MongoDB
- Replace in-memory data with database
- Mongoose schemas and models
- Advanced queries and relationships
- Your API will persist data!

---

*Good luck! Build something amazing! 🚀*
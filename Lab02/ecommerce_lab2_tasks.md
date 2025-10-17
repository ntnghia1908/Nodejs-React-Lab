# Lab 02: Product Catalog Database - Tasks & Assignments

**Duration:** 2.5 hours | **Points:** 60

---

## ⚠️ Before You Start

**Required:**
1. ✅ Complete Lab 01 (Express API Foundation)
2. ✅ Read **Lab 02 Guide & Sample Code** document
3. ✅ MongoDB Atlas account OR local MongoDB installed
4. ✅ Test MongoDB connection successfully

**Setup:**
```bash
cd ecommerce-backend
npm install mongoose
```

**Create/Update `.env`:**
```env
MONGODB_URI=your-mongodb-connection-string
PORT=3000
NODE_ENV=development
```

---

## ✏️ Task 1: Database Models & Relationships (20 points)

### 🎯 Real-World Application
Amazon's product database handles millions of products across thousands of categories. Every product has relationships - categories, brands, reviews, orders. In this task, you'll design database schemas that scale to handle real e-commerce complexity!

### Requirements

**1. Complete Category Model** (`models/Category.js`):

Add these features to the Category schema provided in the guide:

**Additional Fields:**
```javascript
{
    parentCategory: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Category',
        default: null
    },
    level: {
        type: Number,
        default: 0  // 0 = root, 1 = subcategory, etc.
    },
    imageUrl: String,
    metaTitle: String,
    metaDescription: String,
    displayOrder: {
        type: Number,
        default: 0
    }
}
```

**Virtual Field - Subcategories:**
```javascript
categorySchema.virtual('subcategories', {
    ref: 'Category',
    localField: '_id',
    foreignField: 'parentCategory'
});
```

**Instance Methods:**
- `getSubcategories()` - Get all subcategories
- `getAllProducts()` - Get products in this category
- `getProductCount()` - Count products

**Static Methods:**
- `getRootCategories()` - Get all root categories (level 0)
- `getCategoryTree()` - Get hierarchical category structure

**2. Enhanced Product Model** (`models/Product.js`):

Beyond the guide's Product model, add:

**Additional Fields:**
```javascript
{
    sku: {
        type: String,
        unique: true,
        required: true
    },
    weight: Number,  // in kg
    dimensions: {
        length: Number,
        width: Number,
        height: Number
    },
    tags: [String],
    salePrice: Number,
    onSale: {
        type: Boolean,
        default: false
    },
    saleStartDate: Date,
    saleEndDate: Date,
    metadata: {
        views: { type: Number, default: 0 },
        favorites: { type: Number, default: 0 }
    }
}
```

**Virtual Fields:**
- `finalPrice` - Returns salePrice if on sale, else price
- `discountAmount` - Calculate discount in dollars
- `isOnSale` - Check if currently on sale (check dates)

**Instance Methods:**
- `incrementViews()` - Increase view count
- `addToFavorites()` - Increase favorites count
- `checkAvailability(quantity)` - Check if enough stock
- `applyDiscount(percentage, startDate, endDate)` - Set sale

**Static Methods:**
- `getOnSaleProducts()` - Get all products currently on sale
- `getLowStockProducts(threshold)` - Get products with stock < threshold
- `getMostViewed(limit)` - Get most viewed products

**3. Create Review Model** (`models/Review.js`):

```javascript
const reviewSchema = new mongoose.Schema({
    product: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Product',
        required: true
    },
    user: {
        name: String,
        email: String,
        required: true
    },
    rating: {
        type: Number,
        required: true,
        min: 1,
        max: 5
    },
    title: {
        type: String,
        required: true,
        maxlength: 100
    },
    comment: {
        type: String,
        required: true,
        minlength: 10,
        maxlength: 1000
    },
    verified: {
        type: Boolean,
        default: false  // true if user actually purchased
    },
    helpful: {
        type: Number,
        default: 0
    },
    images: [String]
}, {
    timestamps: true
});

// TODO: Add indexes
// TODO: Add post-save hook to update product rating
// TODO: Add validation
```

**Post-save Middleware:**
- Update product's `rating` and `numReviews` when review is created/deleted
- Calculate average rating from all reviews

**4. Implement Relationships:**

Test all relationships work:
- Category has many Products
- Product belongs to Category
- Product has many Reviews
- Reviews belong to Product

### Starter Code

**`models/Category.js` additions:**
```javascript
// Add to existing Category model

categorySchema.virtual('subcategories', {
    ref: 'Category',
    localField: '_id',
    foreignField: 'parentCategory'
});

categorySchema.methods.getSubcategories = async function() {
    return await mongoose.model('Category').find({ parentCategory: this._id });
};

categorySchema.methods.getAllProducts = async function() {
    const Product = mongoose.model('Product');
    return await Product.find({ category: this._id, isActive: true });
};

// TODO: Implement getProductCount()

categorySchema.statics.getRootCategories = function() {
    // TODO: Find categories where parentCategory is null and level is 0
};

categorySchema.statics.getCategoryTree = async function() {
    // TODO: Build hierarchical structure with subcategories
};
```

**`models/Review.js`:**
```javascript
const mongoose = require('mongoose');

const reviewSchema = new mongoose.Schema({
    // TODO: Add all fields from requirements
}, {
    timestamps: true
});

// Indexes
reviewSchema.index({ product: 1, createdAt: -1 });

// Update product rating after review is saved
reviewSchema.post('save', async function() {
    const Product = mongoose.model('Product');
    const Review = mongoose.model('Review');
    
    // TODO: Calculate average rating for this product
    // TODO: Update product.rating and product.numReviews
});

// Update product rating after review is deleted
reviewSchema.post('remove', async function() {
    // TODO: Recalculate product rating
});

module.exports = mongoose.model('Review', reviewSchema);
```

### Testing

**Test Category Methods:**
```javascript
// Get root categories
const rootCategories = await Category.getRootCategories();

// Get subcategories
const electronics = await Category.findOne({ slug: 'electronics' });
const subcategories = await electronics.getSubcategories();

// Get products in category
const products = await electronics.getAllProducts();
```

**Test Product Methods:**
```javascript
// Check availability
const product = await Product.findById(productId);
const available = product.checkAvailability(5);

// Apply discount
await product.applyDiscount(20, new Date(), new Date('2025-12-31'));

// Get on sale products
const onSale = await Product.getOnSaleProducts();
```

**Test Review Creation:**
```javascript
// Create review
const review = await Review.create({
    product: productId,
    user: { name: 'John Doe', email: 'john@example.com' },
    rating: 5,
    title: 'Great product!',
    comment: 'This product exceeded my expectations...'
});

// Check product rating updated
const product = await Product.findById(productId);
console.log('New rating:', product.rating);
console.log('Number of reviews:', product.numReviews);
```

### Expected Behavior
- ✓ All models have required and optional fields
- ✓ Virtual fields calculate correctly
- ✓ Instance methods work on documents
- ✓ Static methods work on models
- ✓ Relationships populate correctly
- ✓ Review creation updates product rating automatically
- ✓ Category hierarchy works (parent/child)

---

## ✏️ Task 2: Complete CRUD API with Database (20 points)

### 🎯 Real-World Application
Shopify, WooCommerce, and BigCommerce all provide complete CRUD APIs for products and categories. Store owners manage thousands of products through these APIs. In this task, you'll build production-ready CRUD endpoints that handle real database operations!

### Requirements

**1. Complete Category Routes** (`routes/categories.js`):

**GET `/api/categories`** - Get all categories
```javascript
// Query params:
// - includeInactive: boolean (default: false)
// - includeSubcategories: boolean (default: false)
// Response: Array of categories with product counts
```

**GET `/api/categories/:slug`** - Get category by slug
```javascript
// Populate: subcategories, product count
// Return 404 if not found
```

**POST `/api/categories`** - Create category
```javascript
// Input: { name, description, parentCategory, image, etc. }
// Generate slug automatically
// Set level based on parent
// Return created category
```

**PUT `/api/categories/:id`** - Update category
```javascript
// Allow updating: name, description, image, displayOrder, isActive
// Don't allow: _id, slug change
// If name changes, regenerate slug
```

**DELETE `/api/categories/:id`** - Delete category
```javascript
// Check if category has products
// If has products, return 400 error
// If no products, delete category
// Also delete subcategories
```

**GET `/api/categories/:id/products`** - Get products in category
```javascript
// Include pagination
// Include filters (price, brand, etc.)
// Populate product category field
```

**GET `/api/categories/tree`** - Get category hierarchy
```javascript
// Return nested structure:
{
    "success": true,
    "data": [
        {
            "_id": "...",
            "name": "Electronics",
            "slug": "electronics",
            "productCount": 25,
            "subcategories": [
                {
                    "_id": "...",
                    "name": "Laptops",
                    "slug": "laptops",
                    "productCount": 10
                }
            ]
        }
    ]
}
```

**2. Complete Product Routes** (`routes/products.js`):

Update your Lab 1 routes to use database:

**All routes must:**
- Use Mongoose models (not in-memory data)
- Populate category field
- Handle ObjectId validation errors
- Return proper error messages
- Use try-catch for all async operations

**Additional endpoints:**

**GET `/api/products/slug/:slug`** - Get product by slug
```javascript
// More SEO-friendly than ID
// Return 404 if not found
// Populate category
```

**GET `/api/products/on-sale`** - Get sale products
```javascript
// Use Product.getOnSaleProducts() method
// Include pagination
// Sort by discount percentage
```

**GET `/api/products/low-stock`** - Get low stock products
```javascript
// Query param: threshold (default: 10)
// Return products with stock < threshold
// Admin only (add later in auth lab)
```

**PATCH `/api/products/:id/stock`** - Update stock
```javascript
// Input: { quantity: number, operation: 'add' | 'subtract' | 'set' }
// add: Increase stock
// subtract: Decrease stock (check not negative)
// set: Set exact stock level
```

**PATCH `/api/products/:id/views`** - Increment views
```javascript
// Call product.incrementViews()
// Return updated product
```

**3. Review Routes** (`routes/reviews.js`):

**POST `/api/products/:productId/reviews`** - Create review
```javascript
// Input: { user: {name, email}, rating, title, comment, images }
// Validate product exists
// Create review
// Product rating auto-updates via middleware
```

**GET `/api/products/:productId/reviews`** - Get product reviews
```javascript
// Pagination
// Sort by: helpful, recent, rating
// Return reviews with product info
```

**GET `/api/reviews/:id`** - Get single review
```javascript
// Populate product field
```

**PUT `/api/reviews/:id`** - Update review
```javascript
// Allow: rating, title, comment, images
// Recalculate product rating after update
```

**DELETE `/api/reviews/:id`** - Delete review
```javascript
// Product rating auto-updates via middleware
```

**PATCH `/api/reviews/:id/helpful`** - Mark review helpful
```javascript
// Increment helpful count
// Return updated review
```

### Starter Code

**`routes/categories.js`:**
```javascript
const express = require('express');
const router = express.Router();
const Category = require('../models/Category');
const Product = require('../models/Product');

// GET /api/categories
router.get('/', async (req, res, next) => {
    try {
        const { includeInactive, includeSubcategories } = req.query;
        
        const query = {};
        if (includeInactive !== 'true') {
            query.isActive = true;
        }
        
        let categories = Category.find(query).sort({ displayOrder: 1, name: 1 });
        
        if (includeSubcategories === 'true') {
            categories = categories.populate('subcategories');
        }
        
        // TODO: Add virtual populate for productCount
        
        const result = await categories;
        
        res.json({
            success: true,
            count: result.length,
            data: result
        });
    } catch (error) {
        next(error);
    }
});

// POST /api/categories
router.post('/', async (req, res, next) => {
    try {
        // TODO: Create category
        // TODO: If parentCategory provided, validate it exists
        // TODO: Set level based on parent
    } catch (error) {
        next(error);
    }
});

// TODO: Implement other category routes

module.exports = router;
```

**`routes/reviews.js`:**
```javascript
const express = require('express');
const router = express.Router();
const Review = require('../models/Review');
const Product = require('../models/Product');

// POST /api/products/:productId/reviews
router.post('/:productId/reviews', async (req, res, next) => {
    try {
        const { productId } = req.params;
        
        // Verify product exists
        const product = await Product.findById(productId);
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        // TODO: Create review
        // TODO: Review post-save middleware will update product rating
        
    } catch (error) {
        next(error);
    }
});

// TODO: Implement other review routes

module.exports = router;
```

**Update `server.js`:**
```javascript
const reviewRoutes = require('./routes/reviews');
app.use('/api/products', reviewRoutes); // Reviews under products
app.use('/api/reviews', reviewRoutes);   // Direct review access
```

### Testing

```bash
# Create category
curl -X POST http://localhost:3000/api/categories \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Smartphones",
    "description": "Mobile phones and accessories",
    "parentCategory": "ELECTRONICS_CATEGORY_ID"
  }'

# Get category tree
curl http://localhost:3000/api/categories/tree

# Create review
curl -X POST http://localhost:3000/api/products/PRODUCT_ID/reviews \
  -H "Content-Type: application/json" \
  -d '{
    "user": {"name": "John Doe", "email": "john@example.com"},
    "rating": 5,
    "title": "Excellent product!",
    "comment": "This product exceeded all my expectations. Highly recommend!"
  }'

# Update stock
curl -X PATCH http://localhost:3000/api/products/PRODUCT_ID/stock \
  -
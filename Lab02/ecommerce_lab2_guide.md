# Lab 02: Product Catalog Database - Guide & Sample Code

**Duration:** 2.5 hours | **Points:** 60  
**Goal:** Replace in-memory data with MongoDB database for your E-commerce API

## Lab Overview

**Objective:** Learn MongoDB and Mongoose to persist your product catalog data in a real database.

**What You'll Build:** 
- MongoDB database connection
- Mongoose schemas for Products and Categories
- Database CRUD operations
- Data relationships (Category → Products)
- Advanced queries and aggregations

**Learning Style:**
- 📖 **Read** sample code and explanations
- 🧠 **Understand** database concepts
- ✏️ **Complete** tasks in the separate Tasks file
- 🚀 **Test** with real persistent data

**Note:** This lab builds directly on Lab 1. You'll migrate your existing API to use MongoDB!

---

## Setup (10 minutes)

### Install MongoDB

**Option 1: MongoDB Atlas (Cloud - Recommended)**
1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create free account
3. Create free cluster (M0)
4. Create database user (username + password)
5. Whitelist IP: `0.0.0.0/0` (allow all - for development only!)
6. Get connection string:
   ```
   mongodb+srv://<username>:<password>@cluster.mongodb.net/ecommerce?retryWrites=true&w=majority
   ```

**Option 2: Local Installation**
1. Download from [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
2. Install MongoDB Community Edition
3. Start MongoDB:
   ```bash
   # Windows
   net start MongoDB
   
   # Mac
   brew services start mongodb-community
   
   # Linux
   sudo systemctl start mongod
   ```
4. Connection string: `mongodb://localhost:27017/ecommerce`

### Install Mongoose

```bash
cd ecommerce-backend
npm install mongoose
```

### Update .env

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/ecommerce
# OR for local:
# MONGODB_URI=mongodb://localhost:27017/ecommerce

PORT=3000
NODE_ENV=development
```

### Project Structure

```
ecommerce-backend/
├── config/
│   └── db.js              (NEW - Database connection)
├── models/
│   ├── Product.js         (NEW - Product schema)
│   └── Category.js        (NEW - Category schema)
├── routes/
│   ├── products.js        (UPDATE - Use database)
│   └── categories.js      (UPDATE - Use database)
├── scripts/
│   └── seedData.js        (NEW - Populate database)
├── data/
│   └── products.js        (Keep for seeding)
├── middleware/
│   └── errorHandler.js
├── utils/
│   └── validation.js
├── .env
├── .gitignore
├── server.js              (UPDATE - Connect to DB)
└── package.json
```

---

## Part 1: MongoDB Connection (In class practical)

### 📖 Sample Code: Connecting to MongoDB

**Create `config/db.js`:**

```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
    try {
        const conn = await mongoose.connect(process.env.MONGODB_URI);
        
        console.log(`✅ MongoDB Connected: ${conn.connection.host}`);
        console.log(`📦 Database: ${conn.connection.name}`);
        
    } catch (error) {
        console.error('❌ MongoDB Connection Error:', error.message);
        process.exit(1); // Exit process with failure
    }
};

// Connection event listeners
mongoose.connection.on('connected', () => {
    console.log('Mongoose connected to MongoDB');
});

mongoose.connection.on('error', (err) => {
    console.error('Mongoose connection error:', err);
});

mongoose.connection.on('disconnected', () => {
    console.log('Mongoose disconnected from MongoDB');
});

// Graceful shutdown
process.on('SIGINT', async () => {
    await mongoose.connection.close();
    console.log('MongoDB connection closed through app termination');
    process.exit(0);
});

module.exports = connectDB;
```

**Update `server.js`:**

```javascript
const express = require('express');
require('dotenv').config();
const connectDB = require('./config/db');

const app = express();

// Middleware
app.use(express.json());

// Connect to Database
connectDB();

// Routes
const productRoutes = require('./routes/products');
const categoryRoutes = require('./routes/categories');

app.use('/api/products', productRoutes);
app.use('/api/categories', categoryRoutes);

// Home route
app.get('/', (req, res) => {
    res.json({
        message: 'E-commerce API with MongoDB',
        version: '2.0.0',
        database: 'Connected'
    });
});

// Error handlers
const { errorHandler, notFound } = require('./middleware/errorHandler');
app.use(notFound);
app.use(errorHandler);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`🚀 Server running on http://localhost:${PORT}`);
});
```

### 📚 Code Explanation:

**1. `mongoose.connect(uri)`** - Connects to MongoDB
- Returns a promise (use `await` or `.then()`)
- Connection is maintained for app lifetime
- No need to reconnect for each query

**2. Connection String Format:**
```
mongodb://localhost:27017/ecommerce
         ↑          ↑        ↑
      protocol    host    database

mongodb+srv://user:pass@cluster.mongodb.net/ecommerce
            ↑       ↑           ↑
         username password   cluster
```

**3. Why `process.exit(1)` on error?**
- Can't run app without database
- Exit with code 1 = failure
- Prevents app from running with no DB

**4. Event Listeners:**
- `connected` - Successfully connected
- `error` - Connection error occurred  
- `disconnected` - Lost connection
- Useful for monitoring and debugging

**5. Graceful Shutdown (SIGINT):**
- SIGINT = Ctrl+C pressed
- Close DB connection before exiting
- Prevents data corruption
- Good production practice

**Test the connection:**
```bash
npm run dev
```

Expected output:
```
🚀 Server running on http://localhost:3000
✅ MongoDB Connected: cluster0-shard-00-01.xxxxx.mongodb.net
📦 Database: ecommerce
Mongoose connected to MongoDB
```

---

## Part 2: Mongoose Schemas & Models (In class practical)

### 📖 Sample Code: Category Model

Schemas define the structure of documents. Think of them as blueprints.

**Create `models/Category.js`:**

```javascript
const mongoose = require('mongoose');

const categorySchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Category name is required'],
        unique: true,
        trim: true,
        minlength: [2, 'Category name must be at least 2 characters'],
        maxlength: [50, 'Category name cannot exceed 50 characters']
    },
    slug: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true
    },
    description: {
        type: String,
        maxlength: [500, 'Description cannot exceed 500 characters']
    },
    image: {
        type: String,
        default: 'https://via.placeholder.com/400x200?text=Category'
    },
    isActive: {
        type: Boolean,
        default: true
    }
}, {
    timestamps: true, // Adds createdAt and updatedAt automatically
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
});

// Virtual field - count products in this category
categorySchema.virtual('productCount', {
    ref: 'Product',
    localField: '_id',
    foreignField: 'category',
    count: true
});

// Generate slug from name before saving
categorySchema.pre('save', function(next) {
    if (this.isModified('name')) {
        this.slug = this.name
            .toLowerCase()
            .replace(/[^a-z0-9]+/g, '-')
            .replace(/(^-|-$)/g, '');
    }
    next();
});

// Instance method - Get all products in this category
categorySchema.methods.getProducts = async function() {
    const Product = mongoose.model('Product');
    return await Product.find({ category: this._id });
};

// Static method - Find by slug
categorySchema.statics.findBySlug = function(slug) {
    return this.findOne({ slug: slug.toLowerCase() });
};

module.exports = mongoose.model('Category', categorySchema);
```

### 📚 Code Explanation:

**Schema Definition:**
```javascript
const schema = new mongoose.Schema({
    fieldName: {
        type: DataType,    // String, Number, Boolean, Date, ObjectId
        required: true,    // Must provide value
        unique: true,      // No duplicates allowed
        default: value,    // Value if not provided
        // ... more options
    }
}, {
    timestamps: true  // Auto-add createdAt/updatedAt
});
```

**Field Types:**
- `String` - Text data
- `Number` - Integers and decimals
- `Boolean` - true/false
- `Date` - Timestamps
- `ObjectId` - Reference to another document
- `Array` - Lists `[String]`, `[Number]`, etc.
- `Mixed` - Any type (avoid if possible)

**Field Options:**
- `required` - Must provide value
- `unique` - No duplicates (creates index)
- `default` - Value if not provided
- `trim` - Remove whitespace
- `lowercase/uppercase` - Transform text
- `min/max` - Number boundaries
- `minlength/maxlength` - String length
- `enum` - Allowed values only
- `match` - Regex validation

**Virtual Fields:**
```javascript
categorySchema.virtual('productCount', {
    ref: 'Product',        // Model to count from
    localField: '_id',     // Category's _id
    foreignField: 'category', // Product's category field
    count: true            // Just count, don't populate
});
```
- Not stored in database
- Calculated when accessed
- Must enable in schema options: `toJSON: { virtuals: true }`

**Middleware (Hooks):**
```javascript
// Pre-save: runs BEFORE saving
schema.pre('save', function(next) {
    // Modify document before saving
    this.slug = generateSlug(this.name);
    next(); // Must call next()!
});

// Post-save: runs AFTER saving
schema.post('save', function(doc) {
    console.log('Document saved:', doc._id);
});
```

**Instance Methods** - Available on documents:
```javascript
schema.methods.myMethod = function() {
    // 'this' refers to the document
    return this.name.toUpperCase();
};

// Usage:
const category = await Category.findById(id);
await category.getProducts();
```

**Static Methods** - Available on Model:
```javascript
schema.statics.myMethod = function() {
    // 'this' refers to the Model
    return this.find({ isActive: true });
};

// Usage:
const category = await Category.findBySlug('electronics');
```

---

### 📖 Sample Code: Product Model

**Create `models/Product.js`:**

```javascript
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
    name: {
        type: String,
        required: [true, 'Product name is required'],
        trim: true,
        minlength: [3, 'Product name must be at least 3 characters'],
        maxlength: [100, 'Product name cannot exceed 100 characters']
    },
    slug: {
        type: String,
        unique: true,
        lowercase: true
    },
    description: {
        type: String,
        required: [true, 'Description is required'],
        minlength: [20, 'Description must be at least 20 characters'],
        maxlength: [2000, 'Description cannot exceed 2000 characters']
    },
    price: {
        type: Number,
        required: [true, 'Price is required'],
        min: [0, 'Price cannot be negative'],
        max: [1000000, 'Price too high']
    },
    compareAtPrice: {
        type: Number,
        min: [0, 'Compare price cannot be negative']
    },
    category: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Category',
        required: [true, 'Category is required']
    },
    brand: {
        type: String,
        required: [true, 'Brand is required'],
        trim: true
    },
    stock: {
        type: Number,
        required: true,
        min: [0, 'Stock cannot be negative'],
        default: 0
    },
    images: [{
        type: String,
        required: true
    }],
    features: [{
        type: String,
        trim: true
    }],
    specifications: {
        type: Map,
        of: String
    },
    rating: {
        type: Number,
        default: 0,
        min: [0, 'Rating cannot be negative'],
        max: [5, 'Rating cannot exceed 5']
    },
    numReviews: {
        type: Number,
        default: 0,
        min: [0, 'Number of reviews cannot be negative']
    },
    featured: {
        type: Boolean,
        default: false
    },
    isActive: {
        type: Boolean,
        default: true
    }
}, {
    timestamps: true,
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
});

// Indexes for better query performance
productSchema.index({ name: 'text', description: 'text', brand: 'text' });
productSchema.index({ category: 1, price: 1 });
productSchema.index({ featured: 1, rating: -1 });

// Virtual - Calculate discount percentage
productSchema.virtual('discountPercentage').get(function() {
    if (this.compareAtPrice && this.compareAtPrice > this.price) {
        return Math.round(((this.compareAtPrice - this.price) / this.compareAtPrice) * 100);
    }
    return 0;
});

// Virtual - Check if in stock
productSchema.virtual('inStock').get(function() {
    return this.stock > 0;
});

// Generate slug from name before saving
productSchema.pre('save', function(next) {
    if (this.isModified('name')) {
        this.slug = this.name
            .toLowerCase()
            .replace(/[^a-z0-9]+/g, '-')
            .replace(/(^-|-$)/g, '')
            + '-' + Date.now();
    }
    next();
});

// Ensure at least one image
productSchema.pre('save', function(next) {
    if (this.images.length === 0) {
        this.images.push('https://via.placeholder.com/600x400?text=Product');
    }
    next();
});

// Static method - Find by slug
productSchema.statics.findBySlug = function(slug) {
    return this.findOne({ slug, isActive: true }).populate('category');
};

// Static method - Search products
productSchema.statics.searchProducts = function(query) {
    return this.find(
        { $text: { $search: query }, isActive: true },
        { score: { $meta: 'textScore' } }
    ).sort({ score: { $meta: 'textScore' } });
};

// Instance method - Update stock
productSchema.methods.updateStock = async function(quantity) {
    this.stock += quantity;
    if (this.stock < 0) this.stock = 0;
    return await this.save();
};

// Instance method - Check if available
productSchema.methods.isAvailable = function(quantity = 1) {
    return this.isActive && this.stock >= quantity;
};

module.exports = mongoose.model('Product', productSchema);
```

### 📚 Code Explanation:

**Key Features:**

**1. ObjectId Reference (Category):**
```javascript
category: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Category'
}
```
- Stores MongoDB ObjectId of category
- Like foreign key in SQL
- Use `.populate('category')` to get full category data

**2. Arrays:**
```javascript
images: [{
    type: String
}]
// Stores: ["url1.jpg", "url2.jpg", "url3.jpg"]
```

**3. Map (Key-Value pairs):**
```javascript
specifications: {
    type: Map,
    of: String
}
// Stores: { "Weight": "1.5kg", "Dimensions": "30x20x10cm" }
```

**4. Text Index for Search:**
```javascript
productSchema.index({ 
    name: 'text', 
    description: 'text', 
    brand: 'text' 
});
```
- Enables full-text search
- Can search across multiple fields
- Use with `$text` query

**5. Compound Index:**
```javascript
productSchema.index({ category: 1, price: 1 });
```
- Optimizes queries filtering by category AND price
- `1` = ascending, `-1` = descending

**6. Virtual with Calculation:**
```javascript
productSchema.virtual('discountPercentage').get(function() {
    return Math.round(((this.compareAtPrice - this.price) / this.compareAtPrice) * 100);
});
```
- Calculates discount on the fly
- Not stored in database
- Saves storage space

---

## Part 3: CRUD Operations with Mongoose (In class practical)

### 📖 Sample Code: Basic CRUD

**Update `routes/products.js`:**

```javascript
const express = require('express');
const router = express.Router();
const Product = require('../models/Product');
const Category = require('../models/Category');

// ========== CREATE - POST /api/products ==========
router.post('/', async (req, res, next) => {
    try {
        const {
            name, description, price, compareAtPrice,
            category, brand, stock, images, features, specifications
        } = req.body;
        
        // Verify category exists
        const categoryExists = await Category.findById(category);
        if (!categoryExists) {
            return res.status(404).json({
                success: false,
                message: 'Category not found'
            });
        }
        
        // Create product
        const product = await Product.create({
            name,
            description,
            price,
            compareAtPrice,
            category,
            brand,
            stock,
            images,
            features,
            specifications
        });
        
        // Populate category before sending response
        await product.populate('category');
        
        res.status(201).json({
            success: true,
            message: 'Product created successfully',
            data: product
        });
        
    } catch (error) {
        next(error);
    }
});

// ========== READ - GET /api/products ==========
router.get('/', async (req, res, next) => {
    try {
        const {
            category,
            brand,
            minPrice,
            maxPrice,
            minRating,
            inStock,
            featured,
            search,
            sort,
            page = 1,
            limit = 12
        } = req.query;
        
        // Build query
        const query = { isActive: true };
        
        if (category) query.category = category;
        if (brand) query.brand = brand;
        if (minPrice || maxPrice) {
            query.price = {};
            if (minPrice) query.price.$gte = parseFloat(minPrice);
            if (maxPrice) query.price.$lte = parseFloat(maxPrice);
        }
        if (minRating) query.rating = { $gte: parseFloat(minRating) };
        if (inStock === 'true') query.stock = { $gt: 0 };
        if (featured) query.featured = featured === 'true';
        
        // Text search
        if (search) {
            query.$text = { $search: search };
        }
        
        // Sort
        let sortOption = {};
        if (sort) {
            const sortField = sort.startsWith('-') ? sort.slice(1) : sort;
            const sortOrder = sort.startsWith('-') ? -1 : 1;
            sortOption[sortField] = sortOrder;
        } else {
            sortOption = { createdAt: -1 }; // Default: newest first
        }
        
        // Pagination
        const skip = (parseInt(page) - 1) * parseInt(limit);
        
        // Execute query
        const products = await Product.find(query)
            .populate('category', 'name slug')
            .sort(sortOption)
            .skip(skip)
            .limit(parseInt(limit));
        
        // Get total count
        const total = await Product.countDocuments(query);
        
        res.json({
            success: true,
            count: products.length,
            total,
            page: parseInt(page),
            pages: Math.ceil(total / parseInt(limit)),
            data: products
        });
        
    } catch (error) {
        next(error);
    }
});

// ========== READ ONE - GET /api/products/:id ==========
router.get('/:id', async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id)
            .populate('category', 'name slug description');
        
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
        
    } catch (error) {
        if (error.kind === 'ObjectId') {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        next(error);
    }
});

// ========== UPDATE - PUT /api/products/:id ==========
router.put('/:id', async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id);
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        // If category is being updated, verify it exists
        if (req.body.category && req.body.category !== product.category.toString()) {
            const categoryExists = await Category.findById(req.body.category);
            if (!categoryExists) {
                return res.status(404).json({
                    success: false,
                    message: 'Category not found'
                });
            }
        }
        
        // Update product
        Object.assign(product, req.body);
        await product.save();
        
        await product.populate('category');
        
        res.json({
            success: true,
            message: 'Product updated successfully',
            data: product
        });
        
    } catch (error) {
        next(error);
    }
});

// ========== DELETE - DELETE /api/products/:id ==========
router.delete('/:id', async (req, res, next) => {
    try {
        const product = await Product.findById(req.params.id);
        
        if (!product) {
            return res.status(404).json({
                success: false,
                message: 'Product not found'
            });
        }
        
        await product.deleteOne();
        
        res.json({
            success: true,
            message: 'Product deleted successfully',
            data: { id: product._id }
        });
        
    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

### 📚 Code Explanation:

**CRUD Operations:**

**1. CREATE:**
```javascript
const product = await Product.create({...});
// OR
const product = new Product({...});
await product.save();
```

**2. READ:**
```javascript
// Find all
await Product.find();

// Find with conditions
await Product.find({ price: { $gte: 100 } });

// Find one
await Product.findById(id);
await Product.findOne({ slug: 'product-slug' });
```

**3. UPDATE:**
```javascript
// Method 1: Find, modify, save
const product = await Product.findById(id);
product.price = 99.99;
await product.save();

// Method 2: findByIdAndUpdate
await Product.findByIdAndUpdate(id, { price: 99.99 }, { new: true });
```

**4. DELETE:**
```javascript
// Method 1: Find and delete
const product = await Product.findById(id);
await product.deleteOne();

// Method 2: findByIdAndDelete
await Product.findByIdAndDelete(id);
```

**Query Operators:**

| Operator | Meaning | Example |
|----------|---------|---------|
| `$eq` | Equal | `{ price: { $eq: 100 } }` |
| `$ne` | Not equal | `{ price: { $ne: 100 } }` |
| `$gt` | Greater than | `{ price: { $gt: 100 } }` |
| `$gte` | Greater or equal | `{ price: { $gte: 100 } }` |
| `$lt` | Less than | `{ price: { $lt: 100 } }` |
| `$lte` | Less or equal | `{ price: { $lte: 100 } }` |
| `$in` | In array | `{ category: { $in: [id1, id2] } }` |
| `$text` | Text search | `{ $text: { $search: 'laptop' } }` |

**Populate (Join):**
```javascript
// Simple populate
await Product.find().populate('category');

// Populate specific fields
await Product.find().populate('category', 'name slug');

// Multiple populates
await Product.find()
    .populate('category')
    .populate('reviews');
```

---

## Part 4: Seeding Database (In class practical)

### 📖 Sample Code: Data Seeding Script

**Create `scripts/seedData.js`:**

```javascript
const mongoose = require('mongoose');
require('dotenv').config();
const connectDB = require('../config/db');
const Product = require('../models/Product');
const Category = require('../models/Category');

// Sample categories
const categories = [
    {
        name: 'Electronics',
        description: 'Electronic devices and gadgets',
        image: 'https://via.placeholder.com/400x200?text=Electronics'
    },
    {
        name: 'Clothing',
        description: 'Fashion and apparel',
        image: 'https://via.placeholder.com/400x200?text=Clothing'
    },
    {
        name: 'Home & Garden',
        description: 'Home improvement and garden supplies',
        image: 'https://via.placeholder.com/400x200?text=Home+Garden'
    },
    {
        name: 'Sports',
        description: 'Sports equipment and activewear',
        image: 'https://via.placeholder.com/400x200?text=Sports'
    }
];

// Sample products (will be populated with category IDs)
const products = [
    {
        name: 'Wireless Mouse',
        description: 'Ergonomic wireless mouse with 6 programmable buttons and precision tracking for gaming and productivity',
        price: 29.99,
        compareAtPrice: 39.99,
        brand: 'TechGear',
        stock: 150,
        images: ['https://via.placeholder.com/600x400?text=Wireless+Mouse'],
        features: ['2.4GHz wireless', '6 programmable buttons', 'Ergonomic design', '18-month battery life'],
        specifications: {
            'DPI': '1600',
            'Buttons': '6',
            'Battery Life': '18 months',
            'Connectivity': 'Wireless 2.4GHz'
        },
        rating: 4.5,
        numReviews: 128,
        featured: true,
        category: 'Electronics' // Will be replaced with ObjectId
    },
    // Add more products...
];

const seedData = async () => {
    try {
        // Connect to database
        await connectDB();
        
        console.log('🗑️  Clearing existing data...');
        await Product.deleteMany({});
        await Category.deleteMany({});
        
        console.log('📦 Creating categories...');
        const createdCategories = await Category.insertMany(categories);
        
        console.log(`✅ ${createdCategories.length} categories created`);
        
        // Map category names to IDs
        const categoryMap = {};
        createdCategories.forEach(cat => {
            categoryMap[cat.name] = cat._id;
        });
        
        console.log('📦 Creating products...');
        // Replace category names with IDs
        const productsWithCategoryIds = products.map(product => ({
            ...product,
            category: categoryMap[product.category]
        }));
        
        const createdProducts = await Product.insertMany(productsWithCategoryIds);
        
        console.log(`✅ ${createdProducts.length} products created`);
        console.log('✅ Database seeded successfully!');
        
        process.exit(0);
        
    } catch (error) {
        console.error('❌ Error seeding database:', error);
        process.exit(1);
    }
};

seedData();
```

**Add to `package.json`:**
```json
{
  "scripts": {
    "dev": "nodemon server.js",
    "seed": "node scripts/seedData.js"
  }
}
```

**Run seeding:**
```bash
npm run seed
```

### 📚 Code Explanation:

**Seeding Process:**

1. **Clear existing data** - Start fresh
2. **Create categories first** - Need IDs for products
3. **Map category names to IDs** - Products reference categories
4. **Create products** - With correct category IDs
5. **Exit process** - Done!

**Why Seeding?**
- ✅ Quick database population for development
- ✅ Consistent test data
- ✅ Easy to reset database
- ✅ Share data structure with team

**insertMany vs create:**
```javascript
// insertMany - Faster, less validation
await Product.insertMany([{...}, {...}]);

// create - Runs all middleware and validation
await Product.create([{...}, {...}]);
```

---

## Testing Your Database API

### Using MongoDB Compass

1. Open MongoDB Compass
2. Connect using your connection string
3. Browse `ecommerce` database
4. View `products` and `categories` collections
5. Inspect documents

### Using curl

```bash
# Create product
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Product",
    "description": "This is a test product with enough description",
    "price": 49.99,
    "category": "INSERT_CATEGORY_
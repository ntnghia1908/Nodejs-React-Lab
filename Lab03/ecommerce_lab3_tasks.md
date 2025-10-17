# Lab 03: User Authentication & Authorization - Tasks & Assignments

**Duration:** 2.5 hours | **Points:** 60

---

## ⚠️ Before You Start

**Required:**
1. ✅ Complete Lab 01 & Lab 02 (API + Database)
2. ✅ Read **Lab 03 Guide & Sample Code** document
3. ✅ Understand password hashing and JWT concepts
4. ✅ MongoDB with Products and Categories ready

**Setup:**
```bash
cd ecommerce-backend
npm install bcryptjs jsonwebtoken cookie-parser
```

**Update `.env`:**
```env
MONGODB_URI=your-connection-string
JWT_SECRET=your-super-secret-key-min-32-chars
JWT_EXPIRE=7d
PORT=3000
```

---

## ✏️ Task 1: User Registration & Login System (20 points)

### 🎯 Real-World Application
Every e-commerce site starts with user accounts! When you create an account on Amazon, Shopify, or Etsy, you're using registration and login systems. In this task, you'll build the authentication foundation that powers millions of online shopping accounts!

### Requirements

**1. Complete User Model** (`models/User.js`):

Use the User model from the guide and add these e-commerce specific features:

**Additional Fields:**
```javascript
{
    dateOfBirth: Date,
    preferences: {
        newsletter: { type: Boolean, default: true },
        currency: { type: String, default: 'USD' },
        language: { type: String, default: 'en' }
    },
    accountBalance: {
        type: Number,
        default: 0,
        min: 0
    },
    loyaltyPoints: {
        type: Number,
        default: 0,
        min: 0
    }
}
```

**Ensure all from guide:**
- Password hashing pre-save hook
- `comparePassword()` instance method
- `generateAuthToken()` instance method
- `getPublicProfile()` instance method
- Address subdocument with validation

**2. Authentication Routes** (`routes/auth.js`):

**POST `/api/auth/register`** - Customer registration
```javascript
// Input validation:
// - firstName: required, 2-50 chars
// - lastName: required, 2-50 chars
// - email: required, valid email, unique
// - password: required, min 6 chars
// - phone: optional

// Process:
1. Check if email already exists
2. Validate all inputs
3. Create user (password auto-hashed)
4. Generate JWT token
5. Return token + user profile (no password!)

// Response (201):
{
    "success": true,
    "message": "Registration successful",
    "token": "eyJhbGci...",
    "user": {
        "_id": "...",
        "firstName": "John",
        "lastName": "Doe",
        "email": "john@example.com",
        "fullName": "John Doe",
        "role": "customer",
        "createdAt": "..."
    }
}

// Error responses:
// - 400: Email already registered
// - 400: Validation errors (invalid email, short password, etc.)
```

**POST `/api/auth/login`** - Customer login
```javascript
// Input: { email, password }

// Process:
1. Validate email and password provided
2. Find user by email (include password field!)
3. Check user exists
4. Check account is active
5. Verify password with comparePassword()
6. Update lastLogin timestamp
7. Generate JWT token
8. Return token + user profile

// Response (200):
{
    "success": true,
    "message": "Login successful",
    "token": "eyJhbGci...",
    "user": {
        "_id": "...",
        "fullName": "John Doe",
        "email": "john@example.com",
        "role": "customer",
        "lastLogin": "..."
    }
}

// Error responses:
// - 400: Email and password required
// - 401: Invalid email or password (same message for both!)
// - 401: Account has been deactivated
```

**GET `/api/auth/me`** - Get current user (Protected)
```javascript
// Requires: protect middleware
// Returns: Current user profile

// Response (200):
{
    "success": true,
    "user": {
        "_id": "...",
        "fullName": "John Doe",
        "email": "john@example.com",
        "role": "customer",
        "addresses": [...],
        "wishlist": [...]
    }
}

// Error: 401 if not authenticated
```

**PUT `/api/auth/update-profile`** - Update profile (Protected)
```javascript
// Requires: protect middleware
// Allowed updates: firstName, lastName, phone, dateOfBirth, preferences
// NOT allowed: email, password, role, accountBalance, loyaltyPoints

// Response (200):
{
    "success": true,
    "message": "Profile updated successfully",
    "user": {...}
}
```

**POST `/api/auth/change-password`** - Change password (Protected)
```javascript
// Input: { currentPassword, newPassword }

// Process:
1. Get user with password field
2. Verify currentPassword
3. Update to newPassword (will be hashed by pre-save)
4. Save user
5. Generate new JWT token

// Response (200):
{
    "success": true,
    "message": "Password changed successfully",
    "token": "new-token-here"
}

// Error: 401 if current password incorrect
```

**3. Authentication Middleware** (`middleware/auth.js`):

Implement from guide:
- `protect` - Require login
- `authorize(...roles)` - Require specific roles
- `optionalAuth` - Get user if logged in (optional)

### Starter Code

**`routes/auth.js`:**
```javascript
const express = require('express');
const router = express.Router();
const User = require('../models/User');
const { protect } = require('../middleware/auth');

// POST /api/auth/register
router.post('/register', async (req, res, next) => {
    try {
        const { firstName, lastName, email, password, phone } = req.body;
        
        // TODO: Validate input
        
        // TODO: Check if email exists
        
        // TODO: Create user
        
        // TODO: Generate token
        
        // TODO: Return response
        
    } catch (error) {
        next(error);
    }
});

// POST /api/auth/login
router.post('/login', async (req, res, next) => {
    try {
        // TODO: Implement login logic from guide
    } catch (error) {
        next(error);
    }
});

// GET /api/auth/me
router.get('/me', protect, async (req, res) => {
    // TODO: Return req.user profile
});

// PUT /api/auth/update-profile
router.put('/update-profile', protect, async (req, res, next) => {
    try {
        // TODO: Update allowed fields only
        // Don't allow: email, password, role, accountBalance
    } catch (error) {
        next(error);
    }
});

// POST /api/auth/change-password
router.post('/change-password', protect, async (req, res, next) => {
    try {
        // TODO: Verify current password
        // TODO: Update to new password
        // TODO: Generate new token
    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const authRoutes = require('./routes/auth');
app.use('/api/auth', authRoutes);
```

### Testing

```bash
# Register new customer
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@shop.com",
    "password": "password123",
    "phone": "+84123456789"
  }'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@shop.com",
    "password": "password123"
  }'

# Get current user (use token from login)
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Update profile
curl -X PUT http://localhost:3000/api/auth/update-profile \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "+84987654321",
    "preferences": {
      "newsletter": false
    }
  }'

# Change password
curl -X POST http://localhost:3000/api/auth/change-password \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "currentPassword": "password123",
    "newPassword": "newpassword456"
  }'
```

### Expected Behavior
- ✓ Registration creates user with hashed password
- ✓ Cannot register with duplicate email
- ✓ Login verifies credentials correctly
- ✓ Wrong password returns generic error
- ✓ JWT token includes userId and role
- ✓ Protected routes require valid token
- ✓ Invalid token returns 401
- ✓ Can update profile (allowed fields only)
- ✓ Password change requires current password
- ✓ Password never appears in responses

---

## ✏️ Task 2: Customer Address Management (15 points)

### 🎯 Real-World Application
Amazon, eBay, and all e-commerce sites let customers save multiple shipping addresses. During checkout, customers select from saved addresses. In this task, you'll build the address management system that streamlines the checkout process!

### Requirements

**1. Address Routes** (`routes/addresses.js`):

**GET `/api/addresses`** - Get all addresses (Protected, Customer)
```javascript
// Returns user's saved addresses
// Response:
{
    "success": true,
    "count": 2,
    "data": [
        {
            "_id": "...",
            "fullName": "John Doe",
            "phone": "+84123456789",
            "street": "123 Main St",
            "city": "Ho Chi Minh City",
            "zipCode": "700000",
            "country": "Vietnam",
            "isDefault": true
        }
    ]
}
```

**POST `/api/addresses`** - Add new address (Protected, Customer)
```javascript
// Input:
{
    "fullName": "John Doe",
    "phone": "+84123456789",
    "street": "123 Main St",
    "city": "Ho Chi Minh City",
    "state": "HCMC",
    "zipCode": "700000",
    "country": "Vietnam",
    "isDefault": false
}

// Process:
1. Validate all required fields
2. If isDefault=true, set other addresses to isDefault=false
3. Add address to user.addresses array
4. Save user

// Response (201):
{
    "success": true,
    "message": "Address added successfully",
    "data": { new address }
}
```

**PUT `/api/addresses/:addressId`** - Update address (Protected, Customer)
```javascript
// Can update any address field
// If setting isDefault=true, unset others
```

**DELETE `/api/addresses/:addressId`** - Delete address (Protected, Customer)
```javascript
// Cannot delete if it's the only address
// If deleting default address, set another as default

// Response (200):
{
    "success": true,
    "message": "Address deleted successfully"
}
```

**PATCH `/api/addresses/:addressId/set-default`** - Set as default (Protected)
```javascript
// Set this address as default
// Unset isDefault on all other addresses
```

### Starter Code

**`routes/addresses.js`:**
```javascript
const express = require('express');
const router = express.Router();
const { protect } = require('../middleware/auth');
const User = require('../models/User');

// All routes require authentication
router.use(protect);

// GET /api/addresses
router.get('/', async (req, res) => {
    res.json({
        success: true,
        count: req.user.addresses.length,
        data: req.user.addresses
    });
});

// POST /api/addresses
router.post('/', async (req, res, next) => {
    try {
        const { fullName, phone, street, city, state, zipCode, country, isDefault } = req.body;
        
        // TODO: Validate required fields
        
        // TODO: If isDefault, unset others
        if (isDefault) {
            req.user.addresses.forEach(addr => addr.isDefault = false);
        }
        
        // TODO: Add address
        req.user.addresses.push({
            fullName, phone, street, city, state, zipCode, country, isDefault
        });
        
        await req.user.save();
        
        res.status(201).json({
            success: true,
            message: 'Address added successfully',
            data: req.user.addresses[req.user.addresses.length - 1]
        });
        
    } catch (error) {
        next(error);
    }
});

// PUT /api/addresses/:addressId
router.put('/:addressId', async (req, res, next) => {
    try {
        // TODO: Find address by _id in user.addresses
        // TODO: Update fields
        // TODO: Handle isDefault logic
    } catch (error) {
        next(error);
    }
});

// DELETE /api/addresses/:addressId
router.delete('/:addressId', async (req, res, next) => {
    try {
        // TODO: Check not the only address
        // TODO: Remove address
        // TODO: If was default, set another as default
    } catch (error) {
        next(error);
    }
});

// PATCH /api/addresses/:addressId/set-default
router.patch('/:addressId/set-default', async (req, res, next) => {
    try {
        // TODO: Unset all isDefault
        // TODO: Set this one as default
    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const addressRoutes = require('./routes/addresses');
app.use('/api/addresses', addressRoutes);
```

### Testing

```bash
# Add address
curl -X POST http://localhost:3000/api/addresses \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "John Doe",
    "phone": "+84123456789",
    "street": "123 Nguyen Hue",
    "city": "Ho Chi Minh City",
    "zipCode": "700000",
    "country": "Vietnam",
    "isDefault": true
  }'

# Get all addresses
curl http://localhost:3000/api/addresses \
  -H "Authorization: Bearer YOUR_TOKEN"

# Set address as default
curl -X PATCH http://localhost:3000/api/addresses/ADDRESS_ID/set-default \
  -H "Authorization: Bearer YOUR_TOKEN"

# Delete address
curl -X DELETE http://localhost:3000/api/addresses/ADDRESS_ID \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Expected Behavior
- ✓ Can add multiple addresses
- ✓ Only one address can be default at a time
- ✓ Setting new default unsets previous default
- ✓ Cannot delete last remaining address
- ✓ Deleting default address auto-sets another as default
- ✓ Address validation works (required fields)

---

## ✏️ Task 3: Wishlist Management (10 points)

### 🎯 Real-World Application
Amazon's "Save for Later", Etsy's "Favorites", IKEA's "Shopping List" - these are all wishlist features! Customers save products they're interested in and come back later to buy. In this task, you'll build wishlist functionality that increases customer engagement and sales!

### Requirements

**1. Wishlist Routes** (`routes/wishlist.js`):

**GET `/api/wishlist`** - Get user's wishlist (Protected, Customer)
```javascript
// Populate product details
// Return full product info, not just IDs

// Response:
{
    "success": true,
    "count": 3,
    "data": [
        {
            "_id": "product-id",
            "name": "Wireless Mouse",
            "price": 29.99,
            "images": [...],
            "category": { "name": "Electronics" },
            "inStock": true
        }
    ]
}
```

**POST `/api/wishlist/:productId`** - Add to wishlist (Protected, Customer)
```javascript
// Check product exists
// Check not already in wishlist
// Add product ID to user.wishlist

// Response (200):
{
    "success": true,
    "message": "Product added to wishlist"
}
```

**DELETE `/api/wishlist/:productId`** - Remove from wishlist (Protected, Customer)
```javascript
// Remove product ID from user.wishlist

// Response (200):
{
    "success": true,
    "message": "Product removed from wishlist"
}
```

**DELETE `/api/wishlist`** - Clear entire wishlist (Protected, Customer)
```javascript
// Remove all products from wishlist

// Response (200):
{
    "success": true,
    "message": "Wishlist cleared"
}
```

**POST `/api/wishlist/:productId/move-to-cart`** - Move to cart (Bonus)
```javascript
// Add product to cart (we'll implement cart in next lab)
// Remove from wishlist
// For now, just remove from wishlist
```

### Starter Code

**`routes/wishlist.js`:**
```javascript
const express = require('express');
const router = express.Router();
const { protect } = require('../middleware/auth');
const Product = require('../models/Product');

router.use(protect);

// GET /api/wishlist
router.get('/', async (req, res, next) => {
    try {
        // TODO: Populate wishlist with product details
        await req.user.populate({
            path: 'wishlist',
            select: 'name price images rating stock category',
            populate: { path: 'category', select: 'name slug' }
        });
        
        res.json({
            success: true,
            count: req.user.wishlist.length,
            data: req.user.wishlist
        });
    } catch (error) {
        next(error);
    }
});

// POST /api/wishlist/:productId
router.post('/:productId', async (req, res, next) => {
    try {
        const { productId } = req.params;
        
        // TODO: Check product exists
        
        // TODO: Check not already in wishlist
        
        // TODO: Add to wishlist
        
        // TODO: Save user
        
    } catch (error) {
        next(error);
    }
});

// DELETE /api/wishlist/:productId
router.delete('/:productId', async (req, res, next) => {
    try {
        // TODO: Remove from wishlist array
    } catch (error) {
        next(error);
    }
});

// DELETE /api/wishlist (clear all)
router.delete('/', async (req, res, next) => {
    try {
        req.user.wishlist = [];
        await req.user.save();
        
        res.json({
            success: true,
            message: 'Wishlist cleared'
        });
    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const wishlistRoutes = require('./routes/wishlist');
app.use('/api/wishlist', wishlistRoutes);
```

### Testing

```bash
# Add to wishlist
curl -X POST http://localhost:3000/api/wishlist/PRODUCT_ID \
  -H "Authorization: Bearer YOUR_TOKEN"

# Get wishlist
curl http://localhost:3000/api/wishlist \
  -H "Authorization: Bearer YOUR_TOKEN"

# Remove from wishlist
curl -X DELETE http://localhost:3000/api/wishlist/PRODUCT_ID \
  -H "Authorization: Bearer YOUR_TOKEN"

# Clear wishlist
curl -X DELETE http://localhost:3000/api/wishlist \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Expected Behavior
- ✓ Can add products to wishlist
- ✓ Cannot add same product twice
- ✓ Cannot add non-existent product
- ✓ Wishlist returns full product details (populated)
- ✓ Can remove individual products
- ✓ Can clear entire wishlist
- ✓ Wishlist persists across sessions

---

## ✏️ Task 4: Admin User Management (15 points)

### 🎯 Real-World Application
E-commerce platforms need admin panels to manage customers. Shopify admins can view all customers, search for specific users, deactivate accounts, and view order history. In this task, you'll build admin tools for user management - essential for running an online store!

### Requirements

**1. Admin Routes** (`routes/admin/users.js`):

**GET `/api/admin/users`** - Get all users (Protected, Admin Only)
```javascript
// Query params:
// - role: filter by role (customer/admin)
// - isActive: filter by active status
// - search: search in name, email
// - page, limit: pagination

// Response:
{
    "success": true,
    "results": {
        "users": [...],
        "count": 25,
        "page": 1,
        "pages": 3,
        "total": 67
    }
}
```

**GET `/api/admin/users/:id`** - Get user details (Protected, Admin)
```javascript
// Return user with full details
// Include: addresses, wishlist count, order count (when implemented)
```

**PATCH `/api/admin/users/:id/activate`** - Activate user (Protected, Admin)
```javascript
// Set isActive = true
```

**PATCH `/api/admin/users/:id/deactivate`** - Deactivate user (Protected, Admin)
```javascript
// Set isActive = false
// Deactivated users cannot login
```

**PATCH `/api/admin/users/:id/role`** - Change user role (Protected, Admin)
```javascript
// Input: { role: 'customer' | 'admin' }
// Update user role
// Cannot change own role (security)
```

**DELETE `/api/admin/users/:id`** - Delete user (Protected, Admin)
```javascript
// Soft delete: set isActive = false
// Or hard delete from database
// Cannot delete own account
// Return warning if user has orders
```

**GET `/api/admin/stats/users`** - User statistics (Protected, Admin)
```javascript
// Response:
{
    "success": true,
    "stats": {
        "totalUsers": 152,
        "activeUsers": 145,
        "customersCount": 148,
        "adminsCount": 4,
        "newUsersThisMonth": 12,
        "newUsersToday": 3
    }
}
```

### Starter Code

**`routes/admin/users.js`:**
```javascript
const express = require('express');
const router = express.Router();
const { protect, authorize } = require('../../middleware/auth');
const User = require('../../models/User');

// All routes require admin role
router.use(protect, authorize('admin'));

// GET /api/admin/users
router.get('/', async (req, res, next) => {
    try {
        const {
            role,
            isActive,
            search,
            page = 1,
            limit = 20
        } = req.query;
        
        // Build query
        const query = {};
        if (role) query.role = role;
        if (isActive !== undefined) query.isActive = isActive === 'true';
        if (search) {
            query.$or = [
                { firstName: { $regex: search, $options: 'i' } },
                { lastName: { $regex: search, $options: 'i' } },
                { email: { $regex: search, $options: 'i' } }
            ];
        }
        
        // Execute query
        const skip = (parseInt(page) - 1) * parseInt(limit);
        const users = await User.find(query)
            .select('-password')
            .skip(skip)
            .limit(parseInt(limit))
            .sort({ createdAt: -1 });
        
        const total = await User.countDocuments(query);
        
        res.json({
            success: true,
            results: {
                users,
                count: users.length,
                page: parseInt(page),
                pages: Math.ceil(total / parseInt(limit)),
                total
            }
        });
        
    } catch (error) {
        next(error);
    }
});

// GET /api/admin/users/:id
router.get('/:id', async (req, res, next) => {
    try {
        // TODO: Get user with full details
        // TODO: Populate wishlist
        // TODO: Count addresses
    } catch (error) {
        next(error);
    }
});

// PATCH /api/admin/users/:id/activate
router.patch('/:id/activate', async (req, res, next) => {
    try {
        // TODO: Set isActive = true
    } catch (error) {
        next(error);
    }
});

// PATCH /api/admin/users/:id/deactivate
router.patch('/:id/deactivate', async (req, res, next) => {
    try {
        // TODO: Set isActive = false
    } catch (error) {
        next(error);
    }
});

// PATCH /api/admin/users/:id/role
router.patch('/:id/role', async (req, res, next) => {
    try {
        const { role } = req.body;
        
        // TODO: Check not changing own role
        if (req.params.id === req.user._id.toString()) {
            return res.status(400).json({
                success: false,
                message: 'Cannot change your own role'
            });
        }
        
        // TODO: Update role
        
    } catch (error) {
        next(error);
    }
});

// DELETE /api/admin/users/:id
router.delete('/:id', async (req, res, next) => {
    try {
        // TODO: Check not deleting own account
        // TODO: Delete or deactivate user
    } catch (error) {
        next(error);
    }
});

// GET /api/admin/stats/users
router.get('/stats/users', async (req, res, next) => {
    try {
        // TODO: Calculate statistics
        const totalUsers = await User.countDocuments();
        const activeUsers = await User.countDocuments({ isActive: true });
        const customersCount = await User.countDocuments({ role: 'customer' });
        const adminsCount = await User.countDocuments({ role: 'admin' });
        
        // TODO: Calculate new users this month and today
        
        res.json({
            success: true,
            stats: {
                totalUsers,
                activeUsers,
                customersCount,
                adminsCount
                // Add more stats
            }
        });
    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

**Update `server.js`:**
```javascript
const adminUserRoutes = require('./routes/admin/users');
app.use('/api/admin/users', adminUserRoutes);
```

### Create Admin User (Seeding)

**Add to `scripts/seedDatabase.js`:**
```javascript
// Create admin user
const admin = await User.create({
    firstName: 'Admin',
    lastName: 'User',
    email: 'admin@shop.com',
    password: 'admin123',
    role: 'admin'
});
console.log('✅ Admin user created');
console.log('   Email: admin@shop.com');
console.log('   Password: admin123');
```

### Testing

```bash
# Login as admin first
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@shop.com",
    "password": "admin123"
  }'

# Get all users
curl "http://localhost:3000/api/admin/users?page=1&limit=10" \
  -H "Authorization: Bearer ADMIN_TOKEN"

# Search users
curl "http://localhost:3000/api/admin/users?search=john" \
  -H "Authorization: Bearer ADMIN_TOKEN"

# Get user details
curl http://localhost:3000/api/admin/users/USER_ID \
  -H "Authorization: Bearer ADMIN_TOKEN"

# Deactivate user
curl -X PATCH http://localhost:3000/api/admin/users/USER_ID/deactivate \
  -H "Authorization: Bearer ADMIN_TOKEN"

# Change user role
curl -X PATCH http://localhost:3000/api/admin/users/USER_ID/role \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "admin"}'

# Get user stats
curl http://localhost:3000/api/admin/stats/users \
  -H "Authorization: Bearer ADMIN_TOKEN"

# Try as customer (should fail with 403)
curl http://localhost:3000/api/admin/users \
  -H "Authorization: Bearer CUSTOMER_TOKEN"
```

### Expected Behavior
- ✓ Only admins can access admin routes
- ✓ Customers get 403 Forbidden on admin routes
- ✓ Can list all users with filters
- ✓ Search works across name and email
- ✓ Pagination works correctly
- ✓ Can activate/deactivate users
- ✓ Deactivated users cannot login
- ✓ Can change user roles
- ✓ Cannot change own role or delete own account
- ✓ Statistics calculated correctly

---

## Bonus Tasks (+10 points)

### Bonus 1: Password Reset Flow (+5 points)

Implement forgot password functionality:

**POST `/api/auth/forgot-password`**
- Input: { email }
- Generate reset token (crypto.randomBytes)
- Hash token and save to user
- Set expiration (10 minutes)
- Return token (in real app, send via email)

**POST `/api/auth/reset-password/:token`**
- Input: { password }
- Verify token not expired
- Update password
- Clear reset token
- Return success

### Bonus 2: Email Verification (+5 points)

Implement email verification:

**POST `/api/auth/send-verification`** (Protected)
- Generate verification token
- Save to user
- Return token (in real app, send via email)

**GET `/api/auth/verify-email/:token`**
- Verify token
- Set isEmailVerified = true
- Return success

**Prevent unverified users from:**
- Adding products to cart
- Placing orders
- Show warning message

---

## Submission Requirements (60 points)

### Tasks (50 points)
- ☐ Task 1: User Registration & Login (20 points) - **REQUIRED**
- ☐ Task 2: Customer Address Management (15 points) - **REQUIRED**
- ☐ Task 3: Wishlist Management (10 points)
- ☐ Task 4: Admin User Management (15 points)

### Code Quality (10 points)
- ☐ All endpoints work correctly (4 points)
- ☐ Password security implemented (3 points)
- ☐ JWT authentication works (3 points)

### Bonus (+10 points)
- ☐ Password reset flow (5 points)
- ☐ Email verification (5 points)

---

## Testing Checklist

Before submitting:

### Authentication
- [ ] Register creates user with hashed password
- [ ] Cannot register duplicate email
- [ ] Login verifies credentials
- [ ] Wrong password returns error
- [ ] JWT token generated on login
- [ ] Token includes userId and role
- [ ] Protected routes require token
- [ ] Invalid token returns 401
- [ ] Expired token returns 401
- [ ] Can update profile
- [ ] Can change password
- [ ] Current password verified before change

### Authorization
- [ ] Customer can access customer routes
- [ ] Customer cannot access admin routes (403)
- [ ] Admin can access admin routes
- [ ] Admin can access customer routes
- [ ] Role checked correctly

### Addresses
- [ ] Can add multiple addresses
- [ ] Only one default address at a time
- [ ] Can update addresses
- [ ] Can delete addresses (with validation)
- [ ] Cannot delete last address
- [ ] Address validation works

### Wishlist
- [ ] Can add products to wishlist
- [ ] Cannot add duplicate products
- [ ] Cannot add non-existent products
- [ ] Wishlist populated with product details
- [ ] Can remove from wishlist
- [ ] Can clear wishlist

### Admin Features
- [ ] Admin can view all users
- [ ] Search and filters work
- [ ] Pagination works
- [ ] Can activate/deactivate users
- [ ] Deactivated users cannot login
- [ ] Can change user roles
- [ ] Cannot change own role
- [ ] Cannot delete own account
- [ ] Statistics calculate correctly

---

## Submission Format

**Submit a ZIP file containing:**
```
ecommerce-backend/
├── models/
│   └── User.js
├── routes/
│   ├── auth.js
│   ├── addresses.js
│   ├── wishlist.js
│   └── admin/
│       └── users.js
├── middleware/
│   └── auth.js
├── utils/
│   ├── passwordUtils.js (optional)
│   └── jwtUtils.js (optional)
├── scripts/
│   └── seedDatabase.js (updated with admin user)
├── .env.example
├── server.js
├── package.json
└── SUBMISSION.md
```

**SUBMISSION.md should include:**
- Your name and student ID
- Admin credentials (email/password)
- Test customer credentials
- Completed tasks checklist
- Bonus features implemented
- Known issues or limitations
- Time spent on lab
- Any special notes

---

## Grading Rubric

### Task 1 (20 points)
- User model complete (5 pts)
- Registration endpoint (5 pts)
- Login endpoint (5 pts)
- Profile & password management (5 pts)

### Task 2 (15 points)
- Add/update/delete addresses (8 pts)
- Default address logic (4 pts)
- Validation (3 pts)

### Task 3 (10 points)
- Add/remove wishlist items (5 pts)
- Populate product details (3 pts)
- Clear wishlist (2 pts)

### Task 4 (15 points)
- List users with filters (5 pts)
- User management (activate/deactivate/role) (6 pts)
- Admin authorization (2 pts)
- Statistics (2 pts)

### Code Quality (10 points)
- All endpoints functional (4 pts)
- Security properly implemented (3 pts)
- Error handling (3 pts)

---

## Common Issues & Solutions

### Issue 1: Password not hashing
**Problem:** Password stored in plain text
**Solution:** Check pre-save hook runs and uses bcrypt.hash()

### Issue 2: "jwt malformed" error
**Problem:** Token format incorrect
**Solution:** Extract token correctly: `authorization.split(' ')[1]`

### Issue 3: Password undefined in login
**Problem:** Cannot verify password
**Solution:** Use `.select('+password')` when finding user

### Issue 4: Cannot set default address
**Problem:** Multiple default addresses
**Solution:** Loop through and set all to false before setting new default

### Issue 5: 403 on protected routes
**Problem:** User not authorized
**Solution:** Check JWT_SECRET matches and token is valid

### Issue 6: Admin can't access admin routes
**Problem:** Role not set correctly
**Solution:** Verify admin user has role: 'admin' in database

---

## Security Checklist

Before deploying to production:

### Passwords
- [ ] All passwords hashed with bcrypt
- [ ] Salt rounds >= 10
- [ ] Passwords never returned in responses
- [ ] Password field has `select: false`

### JWT
- [ ] JWT_SECRET is long and random (32+ chars)
- [ ] JWT_SECRET stored in .env (not in code)
- [ ] Token expiration set (7d recommended)
- [ ] Token verified on every protected route
- [ ] Invalid tokens rejected with 401

### Authorization
- [ ] Admin routes check role
- [ ] Users cannot access other users' data
- [ ] Cannot change own role
- [ ] Cannot delete own admin account

### Input Validation
- [ ] Email format validated
- [ ] Password minimum length enforced
- [ ] Required fields checked
- [ ] Sanitize user input

### General
- [ ] HTTPS in production
- [ ] .env not committed to git
- [ ] Error messages don't leak sensitive info
- [ ] Rate limiting (next lab)

---

## Next Week Preview

**Lab 4: Shopping Cart & Order Management**
- Shopping cart system (add/remove items)
- Cart persistence (guest vs logged-in)
- Order creation from cart
- Order status workflow
- Inventory management
- Your e-commerce site will be functional!

**What you'll need from this lab:**
- User authentication (to associate cart/orders with users)
- User addresses (for order shipping)
- User model (to store cart reference)

---

## Additional Resources

**Security:**
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- JWT Best Practices: https://tools.ietf.org/html/rfc8725
- Bcrypt Guide: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

**Tools:**
- Postman: https://www.postman.com/
- JWT Debugger: https://jwt.io/
- MongoDB Compass: https://www.mongodb.com/products/compass

**Testing:**
- Test invalid inputs (empty fields, wrong format)
- Test unauthorized access (no token, wrong role)
- Test edge cases (last address deletion, etc.)

---

*Great work on securing your e-commerce platform! 🔒*
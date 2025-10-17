# Lab 03: User Authentication & Authorization - Guide & Sample Code

**Duration:** 2.5 hours | **Points:** 60  
**Goal:** Build secure user authentication system for your E-commerce platform

## Lab Overview

**Objective:** Learn to implement user authentication with JWT tokens, password hashing, and role-based access control for e-commerce.

**What You'll Build:** 
- User registration and login system
- JWT token-based authentication
- Password security with bcrypt
- Customer vs Admin roles
- Protected routes for cart, orders, admin panel

**Learning Style:**
- 📖 **Read** sample code and explanations
- 🧠 **Understand** authentication concepts
- ✏️ **Complete** tasks in the separate Tasks file
- 🚀 **Test** your secure endpoints

**Note:** This lab integrates with Labs 1-2. Users will be able to shop, manage carts, and place orders!

---

## Setup (5 minutes)

### Install Dependencies

```bash
cd ecommerce-backend
npm install bcryptjs jsonwebtoken cookie-parser
```

**Package explanations:**
- **bcryptjs** - Hash passwords securely (cannot be reversed)
- **jsonwebtoken** - Create and verify JWT tokens
- **cookie-parser** - Parse cookies (optional, for storing tokens)

### Update .env

```env
MONGODB_URI=your-mongodb-uri
JWT_SECRET=your-super-secret-jwt-key-min-32-characters-long
JWT_EXPIRE=7d
JWT_COOKIE_EXPIRE=7
PORT=3000
NODE_ENV=development
```

**⚠️ IMPORTANT:** 
- Never commit `.env` to git!
- Use strong JWT_SECRET (32+ characters)
- Change JWT_SECRET in production

---

## Part 1: Password Security with Bcrypt (In class practical)

### 📖 Understanding Password Security

**❌ NEVER store passwords in plain text!**

```javascript
// CATASTROPHIC - Database leak = all passwords exposed
const user = {
    email: 'customer@shop.com',
    password: 'mypassword123' // ❌ Anyone can read this!
}
```

**✅ ALWAYS hash passwords before storing**

```javascript
// SECURE - Even with database leak, passwords are safe
const user = {
    email: 'customer@shop.com',
    password: '$2a$10$xQZv4bT9K9x...' // ✅ One-way hash, irreversible
}
```

### 📚 How Password Hashing Works

**Hashing Process:**
```
Plain Password → Bcrypt + Salt → Hashed Password
"password123" → bcrypt.hash() → "$2a$10$xQZv4bT..."

Key Properties:
✅ One-way: Cannot reverse hash to get password
✅ Unique: Same password produces different hashes (salt)
✅ Slow: Intentionally slow to prevent brute force
✅ Verifiable: Can verify password matches hash
```

**Why Bcrypt for E-commerce?**
- Protects customer accounts from breaches
- Industry standard used by Amazon, eBay, Shopify
- Adjustable security level (salt rounds)
- Built-in random salt generation

### 📖 Sample Code: Basic Password Operations

**Create `utils/passwordUtils.js`:**

```javascript
const bcrypt = require('bcryptjs');

// Hash a password
const hashPassword = async (password) => {
    const salt = await bcrypt.genSalt(10); // Generate salt
    return await bcrypt.hash(password, salt);
};

// Compare password with hash
const comparePassword = async (password, hash) => {
    return await bcrypt.compare(password, hash);
};

// Demo function
async function demo() {
    const plainPassword = 'mySecurePassword123';
    
    console.log('\n📝 Original password:', plainPassword);
    
    // Hash password
    const hashed = await hashPassword(plainPassword);
    console.log('🔒 Hashed password:', hashed);
    console.log('📏 Hash length:', hashed.length, 'characters');
    
    // Hash same password again - different result!
    const hashed2 = await hashPassword(plainPassword);
    console.log('🔒 Second hash:', hashed2);
    console.log('❓ Hashes match?', hashed === hashed2); // false!
    
    // Verify correct password
    const isMatch = await comparePassword(plainPassword, hashed);
    console.log('\n✅ Correct password:', isMatch); // true
    
    // Verify wrong password
    const isWrong = await comparePassword('wrongPassword', hashed);
    console.log('❌ Wrong password:', isWrong); // false
}

module.exports = { hashPassword, comparePassword };

// Run demo if file executed directly
if (require.main === module) {
    demo().catch(console.error);
}
```

**Run demo:**
```bash
node utils/passwordUtils.js
```

**Expected output:**
```
📝 Original password: mySecurePassword123
🔒 Hashed password: $2a$10$xQZv4bT9K9xQZv4bT9K9xeHRQZv4bT9K9xQZv4bT9K9x
📏 Hash length: 60 characters
🔒 Second hash: $2a$10$yRZw5cU0L0yRZw5cU0L0yfISRZw5cU0L0yRZw5cU0L0y
❓ Hashes match? false

✅ Correct password: true
❌ Wrong password: false
```

### 📚 Code Explanation:

**1. `bcrypt.genSalt(rounds)`** - Generate random salt
- `rounds` - Cost factor (10 = 2^10 = 1024 iterations)
- Higher rounds = more secure but slower
- 10 is standard for most applications

**2. `bcrypt.hash(password, salt)`** - Create hash
- Combines password with salt
- Returns 60-character hash string
- Same password + different salt = different hash

**3. `bcrypt.compare(plain, hash)`** - Verify password
- Extracts salt from hash automatically
- Compares hashed plain password with stored hash
- Returns true/false

**Salt Rounds Comparison:**

| Rounds | Time | Security Level | Use Case |
|--------|------|----------------|----------|
| 8 | ~40ms | Minimum | Not recommended |
| 10 | ~80ms | Standard | E-commerce (✓) |
| 12 | ~320ms | High | Banking apps |
| 14 | ~1300ms | Very High | Overkill for most |

**Why Different Hashes for Same Password?**
- Random salt makes each hash unique
- Prevents rainbow table attacks
- Two customers with "password123" have different hashes
- Attacker can't tell if users have same password

---

## Part 2: JWT Authentication (In class practical)

### 📖 Understanding JWT

**What is JWT?**
JSON Web Token - A compact, secure way to transmit user information between client and server.

**JWT Structure:**
```
header.payload.signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9  ← Header (algorithm)
.
eyJ1c2VySWQiOiI2MWQyMzQiLCJyb2xlIjoiY3VzdG9tZXIifQ  ← Payload (data)
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV  ← Signature (verification)
```

**How JWT Works in E-commerce:**
```
1. Customer logs in → Server verifies credentials
2. Server creates JWT with user info (userId, role)
3. Server signs JWT with secret key
4. Server sends JWT to customer
5. Customer stores JWT (localStorage/cookie)
6. Customer includes JWT in every request
7. Server verifies JWT signature
8. Server trusts user info in JWT
```

**JWT vs Session Cookies:**

| Feature | JWT | Session Cookies |
|---------|-----|-----------------|
| Storage | Client-side | Server-side |
| Scalability | ✅ Easy | ⚠️ Complex |
| Mobile Apps | ✅ Perfect | ❌ Difficult |
| Revocation | ⚠️ Harder | ✅ Easy |
| Use Case | Modern APIs | Traditional apps |

### 📖 Sample Code: JWT Basics

**Create `utils/jwtUtils.js`:**

```javascript
const jwt = require('jsonwebtoken');

const JWT_SECRET = process.env.JWT_SECRET || 'fallback-secret-for-dev-only';
const JWT_EXPIRE = process.env.JWT_EXPIRE || '7d';

// Generate JWT token
const generateToken = (userId, role) => {
    const payload = {
        userId,
        role,
        iat: Date.now() // Issued at
    };
    
    return jwt.sign(payload, JWT_SECRET, {
        expiresIn: JWT_EXPIRE
    });
};

// Verify JWT token
const verifyToken = (token) => {
    try {
        return jwt.verify(token, JWT_SECRET);
    } catch (error) {
        if (error.name === 'TokenExpiredError') {
            throw new Error('Token expired. Please login again.');
        }
        if (error.name === 'JsonWebTokenError') {
            throw new Error('Invalid token. Please login again.');
        }
        throw error;
    }
};

// Demo function
function demo() {
    console.log('\n🎫 JWT Token Demo\n');
    
    // Generate token for customer
    const customerToken = generateToken('507f1f77bcf86cd799439011', 'customer');
    console.log('Customer Token:');
    console.log(customerToken);
    console.log('\nToken Length:', customerToken.length);
    
    // Decode token (no verification)
    const decoded = jwt.decode(customerToken);
    console.log('\n📦 Token Payload:');
    console.log(decoded);
    
    // Verify token
    console.log('\n✅ Verifying token...');
    const verified = verifyToken(customerToken);
    console.log('Verified! User ID:', verified.userId);
    console.log('Role:', verified.role);
    console.log('Expires:', new Date(verified.exp * 1000).toLocaleString());
    
    // Test wrong secret
    console.log('\n❌ Testing with wrong secret...');
    try {
        jwt.verify(customerToken, 'wrong-secret');
    } catch (error) {
        console.log('Error:', error.message);
    }
}

module.exports = { generateToken, verifyToken };

// Run demo
if (require.main === module) {
    demo();
}
```

**Run demo:**
```bash
node utils/jwtUtils.js
```

### 📚 Code Explanation:

**1. Token Payload:**
```javascript
{
    userId: "507f...",    // MongoDB ObjectId
    role: "customer",     // User role for authorization
    iat: 1634567890,      // Issued at (auto-added)
    exp: 1635172690       // Expires (from expiresIn option)
}
```

**2. Security Notes:**
- 🔒 Never store sensitive data in JWT (passwords, credit cards)
- 🔑 Keep JWT_SECRET complex and secret
- ⏰ Use reasonable expiration (7 days for e-commerce)
- 🌐 Always use HTTPS in production
- 🚫 Don't store JWT in localStorage (XSS vulnerable)

**3. Token Verification Errors:**
- `TokenExpiredError` - Token has expired
- `JsonWebTokenError` - Invalid signature or format
- Both should prompt user to login again

---

## Part 3: User Model with Authentication (In class practical)

### 📖 Sample Code: E-commerce User Model

**Create `models/User.js`:**

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

const addressSchema = new mongoose.Schema({
    fullName: {
        type: String,
        required: true
    },
    phone: {
        type: String,
        required: true
    },
    street: {
        type: String,
        required: true
    },
    city: {
        type: String,
        required: true
    },
    state: String,
    zipCode: {
        type: String,
        required: true
    },
    country: {
        type: String,
        required: true,
        default: 'Vietnam'
    },
    isDefault: {
        type: Boolean,
        default: false
    }
}, { _id: true });

const userSchema = new mongoose.Schema({
    firstName: {
        type: String,
        required: [true, 'First name is required'],
        trim: true,
        minlength: [2, 'First name must be at least 2 characters']
    },
    lastName: {
        type: String,
        required: [true, 'Last name is required'],
        trim: true,
        minlength: [2, 'Last name must be at least 2 characters']
    },
    email: {
        type: String,
        required: [true, 'Email is required'],
        unique: true,
        lowercase: true,
        trim: true,
        match: [/^\S+@\S+\.\S+$/, 'Please enter a valid email']
    },
    password: {
        type: String,
        required: [true, 'Password is required'],
        minlength: [6, 'Password must be at least 6 characters'],
        select: false // Don't include in queries by default
    },
    phone: {
        type: String,
        trim: true
    },
    role: {
        type: String,
        enum: ['customer', 'admin'],
        default: 'customer'
    },
    avatar: {
        type: String,
        default: 'https://via.placeholder.com/150?text=User'
    },
    addresses: [addressSchema],
    wishlist: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'Product'
    }],
    isActive: {
        type: Boolean,
        default: true
    },
    isEmailVerified: {
        type: Boolean,
        default: false
    },
    lastLogin: Date,
    resetPasswordToken: String,
    resetPasswordExpire: Date
}, {
    timestamps: true,
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
});

// Virtual - Full name
userSchema.virtual('fullName').get(function() {
    return `${this.firstName} ${this.lastName}`;
});

// Virtual - Default address
userSchema.virtual('defaultAddress').get(function() {
    return this.addresses.find(addr => addr.isDefault) || this.addresses[0];
});

// ========== MIDDLEWARE: Hash password before saving ==========
userSchema.pre('save', async function(next) {
    // Only hash if password is new or modified
    if (!this.isModified('password')) {
        return next();
    }
    
    try {
        const salt = await bcrypt.genSalt(10);
        this.password = await bcrypt.hash(this.password, salt);
        next();
    } catch (error) {
        next(error);
    }
});

// ========== INSTANCE METHOD: Compare password ==========
userSchema.methods.comparePassword = async function(candidatePassword) {
    try {
        return await bcrypt.compare(candidatePassword, this.password);
    } catch (error) {
        throw new Error('Password comparison failed');
    }
};

// ========== INSTANCE METHOD: Generate JWT ==========
userSchema.methods.generateAuthToken = function() {
    return jwt.sign(
        { 
            userId: this._id, 
            role: this.role,
            email: this.email
        },
        process.env.JWT_SECRET,
        { expiresIn: process.env.JWT_EXPIRE || '7d' }
    );
};

// ========== INSTANCE METHOD: Get public profile ==========
userSchema.methods.getPublicProfile = function() {
    const user = this.toObject();
    delete user.password;
    delete user.resetPasswordToken;
    delete user.resetPasswordExpire;
    delete user.__v;
    return user;
};

// ========== INSTANCE METHOD: Update last login ==========
userSchema.methods.updateLastLogin = function() {
    this.lastLogin = new Date();
    return this.save();
};

// ========== STATIC METHOD: Find by email ==========
userSchema.statics.findByEmail = function(email) {
    return this.findOne({ email: email.toLowerCase() });
};

module.exports = mongoose.model('User', userSchema);
```

### 📚 Code Explanation:

**Key E-commerce Features:**

**1. Address Management:**
```javascript
addresses: [addressSchema]
// Multiple shipping addresses
// One can be marked as default
// Used during checkout
```

**2. Wishlist:**
```javascript
wishlist: [{ type: ObjectId, ref: 'Product' }]
// Save products for later
// Can be populated for display
```

**3. Password Security:**
```javascript
password: {
    select: false  // Never return in queries
}
// Must explicitly select: .select('+password')
```

**4. Pre-save Hook:**
```javascript
userSchema.pre('save', async function(next) {
    if (!this.isModified('password')) return next();
    // Only hash if password changed
    this.password = await bcrypt.hash(this.password, 10);
})
```

**5. Instance Methods:**
- `comparePassword()` - Verify login password
- `generateAuthToken()` - Create JWT for user
- `getPublicProfile()` - Remove sensitive fields
- `updateLastLogin()` - Track last login time

**6. Why `select: false` for password?**
```javascript
// Without select: false
const user = await User.findById(id);
console.log(user.password); // Hash visible! ❌

// With select: false
const user = await User.findById(id);
console.log(user.password); // undefined ✅

// When you need password (login)
const user = await User.findOne({ email }).select('+password');
console.log(user.password); // Hash available ✅
```

---

## Part 4: Authentication Routes (In class practical)

### 📖 Sample Code: Register & Login

**Create `routes/auth.js`:**

```javascript
const express = require('express');
const router = express.Router();
const User = require('../models/User');

// ========== REGISTER ==========
router.post('/register', async (req, res, next) => {
    try {
        const { firstName, lastName, email, password, phone } = req.body;
        
        // Check if user already exists
        const existingUser = await User.findByEmail(email);
        if (existingUser) {
            return res.status(400).json({
                success: false,
                message: 'Email already registered'
            });
        }
        
        // Create user (password will be hashed by pre-save hook)
        const user = await User.create({
            firstName,
            lastName,
            email,
            password,
            phone
        });
        
        // Generate JWT token
        const token = user.generateAuthToken();
        
        res.status(201).json({
            success: true,
            message: 'Registration successful',
            token,
            user: user.getPublicProfile()
        });
        
    } catch (error) {
        if (error.code === 11000) {
            return res.status(400).json({
                success: false,
                message: 'Email already registered'
            });
        }
        next(error);
    }
});

// ========== LOGIN ==========
router.post('/login', async (req, res, next) => {
    try {
        const { email, password } = req.body;
        
        // Validate input
        if (!email || !password) {
            return res.status(400).json({
                success: false,
                message: 'Please provide email and password'
            });
        }
        
        // Find user with password field
        const user = await User.findByEmail(email).select('+password');
        
        if (!user) {
            return res.status(401).json({
                success: false,
                message: 'Invalid email or password'
            });
        }
        
        // Check if account is active
        if (!user.isActive) {
            return res.status(401).json({
                success: false,
                message: 'Account has been deactivated'
            });
        }
        
        // Verify password
        const isPasswordMatch = await user.comparePassword(password);
        
        if (!isPasswordMatch) {
            return res.status(401).json({
                success: false,
                message: 'Invalid email or password'
            });
        }
        
        // Update last login
        await user.updateLastLogin();
        
        // Generate token
        const token = user.generateAuthToken();
        
        res.json({
            success: true,
            message: 'Login successful',
            token,
            user: user.getPublicProfile()
        });
        
    } catch (error) {
        next(error);
    }
});

// ========== GET CURRENT USER ==========
router.get('/me', protect, async (req, res) => {
    // req.user set by protect middleware
    res.json({
        success: true,
        user: req.user.getPublicProfile()
    });
});

// ========== LOGOUT (Optional - for cookie-based auth) ==========
router.post('/logout', (req, res) => {
    // For JWT, just delete token on client side
    res.json({
        success: true,
        message: 'Logged out successfully'
    });
});

module.exports = router;
```

### 📚 Code Explanation:

**Registration Flow:**
1. Check if email already exists
2. Create user (password auto-hashed)
3. Generate JWT token
4. Return token + user profile

**Login Flow:**
1. Find user by email (include password)
2. Check account is active
3. Verify password with bcrypt
4. Update last login time
5. Generate JWT token
6. Return token + user profile

**Why Same Error Message?**
```javascript
// Wrong email: "Invalid email or password"
// Wrong password: "Invalid email or password"
```
- Security: Don't reveal if email exists
- Prevents user enumeration attacks
- Standard practice for all e-commerce sites

---

## Part 5: Authentication Middleware (In class practical)

### 📖 Sample Code: Protect Routes

**Create `middleware/auth.js`:**

```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// ========== PROTECT ROUTES (Require Login) ==========
exports.protect = async (req, res, next) => {
    try {
        let token;
        
        // Get token from Authorization header
        if (req.headers.authorization && 
            req.headers.authorization.startsWith('Bearer')) {
            token = req.headers.authorization.split(' ')[1];
        }
        
        // Check if token exists
        if (!token) {
            return res.status(401).json({
                success: false,
                message: 'Please login to access this resource'
            });
        }
        
        // Verify token
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        
        // Get user from token
        const user = await User.findById(decoded.userId);
        
        if (!user) {
            return res.status(401).json({
                success: false,
                message: 'User no longer exists'
            });
        }
        
        if (!user.isActive) {
            return res.status(401).json({
                success: false,
                message: 'Account has been deactivated'
            });
        }
        
        // Attach user to request
        req.user = user;
        next();
        
    } catch (error) {
        if (error.name === 'JsonWebTokenError') {
            return res.status(401).json({
                success: false,
                message: 'Invalid token. Please login again.'
            });
        }
        
        if (error.name === 'TokenExpiredError') {
            return res.status(401).json({
                success: false,
                message: 'Token expired. Please login again.'
            });
        }
        
        res.status(500).json({
            success: false,
            message: 'Authentication error',
            error: error.message
        });
    }
};

// ========== AUTHORIZE ROLES (Admin Only, etc.) ==========
exports.authorize = (...roles) => {
    return (req, res, next) => {
        if (!roles.includes(req.user.role)) {
            return res.status(403).json({
                success: false,
                message: `User role '${req.user.role}' is not authorized to access this resource`
            });
        }
        next();
    };
};

// ========== OPTIONAL AUTH (Get user if logged in) ==========
exports.optionalAuth = async (req, res, next) => {
    try {
        let token;
        
        if (req.headers.authorization && 
            req.headers.authorization.startsWith('Bearer')) {
            token = req.headers.authorization.split(' ')[1];
        }
        
        if (token) {
            const decoded = jwt.verify(token, process.env.JWT_SECRET);
            const user = await User.findById(decoded.userId);
            if (user && user.isActive) {
                req.user = user;
            }
        }
        
        next();
    } catch (error) {
        // Continue without user
        next();
    }
};
```

### 📚 Code Explanation:

**Middleware Flow:**

**1. `protect` middleware:**
```
1. Extract token from "Authorization: Bearer <token>" header
2. Verify token signature with JWT_SECRET
3. Get userId from decoded token
4. Fetch user from database
5. Check user exists and is active
6. Attach user to req.user
7. Call next() to continue to route handler
```

**2. `authorize` middleware:**
```javascript
// Usage:
router.delete('/products/:id', protect, authorize('admin'), deleteProduct);

// Flow:
1. protect middleware runs first (sets req.user)
2. authorize checks if req.user.role is in allowed roles
3. If not authorized, return 403 Forbidden
4. If authorized, continue to route handler
```

**3. `optionalAuth` middleware:**
```javascript
// Usage:
router.get('/products', optionalAuth, getProducts);

// Behavior:
- If user logged in: req.user is set
- If not logged in: req.user is undefined
- Route continues either way
// Use for: Wishlist state, personalized recommendations
```

**Status Codes:**
- `401 Unauthorized` - Not logged in or invalid token
- `403 Forbidden` - Logged in but insufficient permissions

---

## Testing Authentication

### Using curl

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "password": "password123",
    "phone": "+84123456789"
  }'

# Response includes token
{
    "success": true,
    "message": "Registration successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
        "_id": "...",
        "firstName": "John",
        "lastName": "Doe",
        "email": "john@example.com",
        "role": "customer"
    }
}

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "password123"
  }'

# Get current user (protected route)
curl http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"

# Access without token (should fail)
curl http://localhost:3000/api/auth/me
# Response: 401 Unauthorized
```

### Using Postman

1. **Register/Login** - Save token from response
2. **Authorization tab** - Select "Bearer Token"
3. **Paste token** - Use for all protected routes
4. **Test** - Access protected endpoints

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Not Selecting Password Field

```javascript
// WRONG - password undefined!
const user = await User.findOne({ email });
const isMatch = await user.comparePassword(password); // Error!

// RIGHT - explicitly select password
const user = await User.findOne({ email }).select('+password');
const isMatch = await user.comparePassword(password); // Works!
```

### ❌ Mistake 2: Incorrect Token Format

```javascript
// WRONG - includes "Bearer" in token
const token = req.headers.authorization; // "Bearer eyJhbG..."
jwt.verify(token, secret); // Fails!

// RIGHT - extract token only
const token = req.headers.authorization.split(' ')[1];
jwt.verify(token, secret); // Works!
```

### ❌ Mistake 3: Weak JWT Secret

```javascript
// WRONG - too short, guessable
JWT_SECRET=secret123

// RIGHT - long, random
JWT_SECRET=a8f9e7d6c5b4a3f2e1d9c8b7a6f5e4d3c2b1a9f8
```

### ❌ Mistake 4: Not Handling Token Expiration

```javascript
// WRONG - generic error
try {
    jwt.verify(token, secret);
} catch (error) {
    res.status(401).json({ message: 'Error' });
}

// RIGHT - specific error messages
try {
    jwt.verify(token, secret);
} catch (error) {
    if (error.name === 'TokenExpiredError') {
        return res.status(401).json({ 
            message: 'Token expired. Please login again.' 
        });
    }
    // Handle other errors...
}
```

---

## Quick Reference

### Bcrypt

```javascript
// Hash password
const hash = await bcrypt.hash(password, 10);

// Compare password
const isMatch = await bcrypt.compare(password, hash);

// Generate salt
const salt = await bcrypt.genSalt(10);
const hash = await bcrypt.hash(password, salt);
```

### JWT

```javascript
// Generate token
const token = jwt.sign({ userId, role }, JWT_SECRET, { 
    expiresIn: '7d' 
});

// Verify token
const decoded = jwt.verify(token, JWT_SECRET);

// Decode without verify (unsafe!)
const decoded = jwt.decode(token);
```

### Middleware Usage

```javascript
// Require login
router.get('/profile', protect, getProfile);

// Require admin role
router.delete('/users/:id', protect, authorize('admin'), deleteUser);

// Optional auth
router.get('/products', optionalAuth, getProducts);

// Multiple roles
router.post('/products', protect, authorize('admin', 'vendor'), createProduct);
```

---

## Resources

- **Bcrypt Docs:** https://github.com/kelektiv/node.bcrypt.js
- **JWT Docs:** https://jwt.io/
- **OWASP Security:** https://owasp.org/www-project-top-ten/
- **Auth Best Practices:** https://cheatsheetseries.owasp.org/

---

*End of Guide & Sample Code - Now complete the Tasks in the separate file!*
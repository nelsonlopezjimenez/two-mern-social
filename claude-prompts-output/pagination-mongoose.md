# mongo database send a query for all the records syntax and example using mongoose

Here's the syntax and examples for querying all records in MongoDB using Mongoose:

## Basic Syntax

### Find All Records
```javascript
// Basic find all
Model.find()

// With callback (deprecated)
Model.find(callback)

// With promise
Model.find().then().catch()

// With async/await
await Model.find()
```

## Complete Examples

### 1. Simple Find All
```javascript
const User = require('./models/User'); // Your Mongoose model

// Using async/await (recommended)
async function getAllUsers() {
  try {
    const users = await User.find();
    console.log(users);
    return users;
  } catch (error) {
    console.error('Error fetching users:', error);
  }
}

// Using promises
User.find()
  .then(users => {
    console.log(users);
  })
  .catch(error => {
    console.error('Error:', error);
  });
```

### 2. Find All with Specific Fields
```javascript
// Only return specific fields
const users = await User.find({}, 'name email createdAt');

// Or using select()
const users = await User.find().select('name email createdAt');

// Exclude specific fields (note the minus sign)
const users = await User.find().select('-password -__v');
```

### 3. Find All with Sorting and Limiting
```javascript
// Sort by creation date (newest first) and limit to 10
const users = await User.find()
  .sort({ createdAt: -1 })
  .limit(10);

// Sort by name alphabetically
const users = await User.find()
  .sort({ name: 1 });
```

### 4. Find All with Population (for referenced documents)
```javascript
// If User has referenced Posts
const users = await User.find()
  .populate('posts')
  .populate('profile', 'firstName lastName');
```

### 5. Complete Express.js Route Example
```javascript
const express = require('express');
const User = require('./models/User');
const router = express.Router();

// GET all users
router.get('/users', async (req, res) => {
  try {
    const users = await User.find()
      .select('-password') // Exclude password field
      .sort({ createdAt: -1 }) // Sort by newest first
      .limit(100); // Limit to 100 results
    
    res.json({
      success: true,
      count: users.length,
      data: users
    });
  } catch (error) {
    res.status(500).json({
      success: false,
      message: 'Server Error',
      error: error.message
    });
  }
});
```

### 6. Find All with Lean (for better performance)
```javascript
// Returns plain JavaScript objects instead of Mongoose documents
const users = await User.find().lean();
```

### 7. Find All with Pagination
```javascript
async function getUsersWithPagination(page = 1, limit = 10) {
  const skip = (page - 1) * limit;
  
  const users = await User.find()
    .skip(skip)
    .limit(limit)
    .sort({ createdAt: -1 });
    
  const total = await User.countDocuments();
  
  return {
    users,
    totalPages: Math.ceil(total / limit),
    currentPage: page,
    total
  };
}
```

## Model Example
```javascript
// models/User.js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  age: Number,
  isActive: {
    type: Boolean,
    default: true
  }
}, {
  timestamps: true // Adds createdAt and updatedAt
});

module.exports = mongoose.model('User', userSchema);
```

The most common and recommended approach is using `async/await` with proper error handling for modern Node.js applications.
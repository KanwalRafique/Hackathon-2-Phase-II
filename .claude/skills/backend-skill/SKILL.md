---
name: backend-skill
description: Build backend functionality including routes, request/response handling, and database connections.
---

# Backend Development Skill

## Instructions

1. **Routes**
   - Define RESTful endpoints
   - Use proper HTTP methods (GET, POST, PUT, DELETE)
   - Organize routes by feature or resource

2. **Request & Response Handling**
   - Parse request data (JSON, query params, form data)
   - Validate incoming data
   - Send proper HTTP responses with status codes
   - Handle errors gracefully

3. **Database Integration**
   - Connect to a database (SQL or NoSQL)
   - Perform CRUD operations
   - Use environment variables for credentials
   - Ensure connection is secure and efficient

4. **Middleware**
   - Implement logging, authentication, and error-handling middleware
   - Use middleware to process requests before reaching routes

## Best Practices
- Keep endpoints clear and consistent
- Use proper HTTP status codes (200, 201, 400, 404, 500)
- Validate inputs to prevent security issues
- Keep database queries optimized
- Write modular and maintainable code

## Example Structure (Express.js)
```javascript
const express = require('express');
const app = express();
const bodyParser = require('body-parser');
const mongoose = require('mongoose');

// Middleware
app.use(bodyParser.json());

// Database connection
mongoose.connect(process.env.MONGO_URI, { useNewUrlParser: true, useUnifiedTopology: true });

// Routes
app.get('/api/users', (req, res) => {
  // fetch users from DB
  res.status(200).json({ message: 'Users fetched successfully' });
});

app.post('/api/users', (req, res) => {
  // create new user in DB
  res.status(201).json({ message: 'User created successfully' });
});

// Error handling
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});

// Start server
app.listen(3000, () => console.log('Server running on port 3000'));

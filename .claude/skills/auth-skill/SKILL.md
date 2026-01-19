---
name: auth-skill
description: Build a complete authentication system with signup, signin, password hashing, JWT tokens, and integration best practices.
---

# Auth Skill - Signup & Signin

## Instructions

1. **User Signup**
   - Create a user registration endpoint
   - Validate input (email, password strength)
   - Hash passwords securely using bcrypt or argon2
   - Store hashed password in database

2. **User Signin**
   - Authenticate user using email/username and password
   - Compare hashed password with stored hash
   - Generate a JWT token on successful login
   - Set token expiration (e.g., 1h, 24h)

3. **JWT Integration**
   - Use JWT for session management
   - Include user ID and roles in payload
   - Protect sensitive routes using token verification middleware
   - Refresh tokens if needed

4. **Security Best Practices**
   - Use HTTPS in production
   - Implement rate-limiting on login endpoints
   - Prevent SQL/NoSQL injection
   - Use environment variables for secrets (JWT secret, DB credentials)
   - Consider two-factor authentication (2FA)

5. **Better Auth Integration**
   - Optional OAuth providers (Google, GitHub, etc.)
   - Role-based access control (RBAC)
   - Logging and monitoring of authentication events
   - Implement password reset functionality

## Example Structure (Node.js + Express + JWT)
```javascript
import express from "express";
import bcrypt from "bcrypt";
import jwt from "jsonwebtoken";

const app = express();
app.use(express.json());

const users = []; // In-memory storage example

// Signup
app.post("/signup", async (req, res) => {
  const { email, password } = req.body;
  const hashedPassword = await bcrypt.hash(password, 10);
  users.push({ email, password: hashedPassword });
  res.status(201).send("User created");
});

// Signin
app.post("/signin", async (req, res) => {
  const { email, password } = req.body;
  const user = users.find(u => u.email === email);
  if (!user) return res.status(400).send("Invalid credentials");

  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) return res.status(400).send("Invalid credentials");

  const token = jwt.sign({ email }, process.env.JWT_SECRET, { expiresIn: "1h" });
  res.json({ token });
});

// Protected Route Example
app.get("/profile", (req, res) => {
  const authHeader = req.headers.authorization;
  if (!authHeader) return res.status(401).send("Unauthorized");

  const token = authHeader.split(" ")[1];
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    res.json({ message: "Welcome!", payload });
  } catch (err) {
    res.status(401).send("Invalid token");
  }
});

app.listen(3000, () => console.log("Auth server running"));

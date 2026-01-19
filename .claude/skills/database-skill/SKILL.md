---
name: database-skill
description: Build and manage database schemas, tables, and migrations efficiently. Use for backend projects and data-driven applications.
---

# Database Skill: Create Tables, Migrations, Schema Design

## Instructions

1. **Schema Design**
   - Identify entities and relationships
   - Normalize tables to reduce redundancy
   - Define primary and foreign keys

2. **Table Creation**
   - Choose appropriate data types for each column
   - Define constraints (NOT NULL, UNIQUE, DEFAULT)
   - Use indexing for frequently queried fields

3. **Migrations**
   - Use migration tools (e.g., Alembic, Sequelize, Rails migrations)
   - Version control your database schema
   - Apply incremental changes safely

4. **Relationships**
   - One-to-One, One-to-Many, Many-to-Many
   - Use junction tables for many-to-many relationships
   - Define cascading actions (ON DELETE, ON UPDATE)

5. **Best Practices**
   - Keep table and column names descriptive
   - Avoid storing calculated data
   - Document schema changes in migrations
   - Test schema changes in a development environment first

## Example SQL Table
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

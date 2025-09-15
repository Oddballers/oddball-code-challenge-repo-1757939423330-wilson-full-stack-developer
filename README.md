# oddball-code-challenge-repo-1757939423330-wilson-full-stack-developer

# Coding Challenge

## Problem Description
Hi Sarah, this challenge is designed for you as a candidate for the Senior Full Stack Developer position. You will build a REST API with authentication and database integration, leveraging your expertise in Node.js, Express, React, and PostgreSQL/MongoDB.

## Requirements
1. Create a RESTful API for managing a collection of items (e.g., books, products).
2. Implement user authentication using JWT.
3. Ensure that only authenticated users can create, read, update, or delete items.
4. Handle errors appropriately throughout the API.
5. Design a secure database schema using PostgreSQL.
6. Provide a simple frontend using React that allows users to interact with the API.

## Technical Specifications  
- Use Node.js and Express for the backend.
- Use PostgreSQL for the database.
- Implement JWT for authentication.
- Follow security best practices (e.g., input validation, error handling).
- The challenge should be completable in 90 minutes.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const bodyParser = require('body-parser');
const jwt = require('jsonwebtoken');
const { Pool } = require('pg');
const app = express();
const PORT = process.env.PORT || 3000;

app.use(bodyParser.json());

const pool = new Pool({
  user: 'your_user',
  host: 'localhost',
  database: 'your_db',
  password: 'your_password',
  port: 5432,
});

// Placeholder for user authentication
app.post('/api/login', (req, res) => {
  const { username, password } = req.body;
  // Implement user validation logic here
  const token = jwt.sign({ userId: 1 }, 'your_secret', { expiresIn: '1h' });
  res.json({ token });
});

// Placeholder for item management
app.get('/api/items', (req, res) => {
  pool.query('SELECT * FROM items', (error, results) => {
    if (error) {
      return res.status(500).json({ error: 'Internal server error' });
    }
    res.status(200).json(results.rows);
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### File 2: `dbSchema.sql`  
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE items (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE
);
```

### File 3: `App.js`
```javascript
import React, { useEffect, useState } from 'react';
import axios from 'axios';

const App = () => {
  const [items, setItems] = useState([]);

  useEffect(() => {
    const fetchData = async () => {
      const result = await axios.get('/api/items');
      setItems(result.data);
    };
    fetchData();
  }, []);

  return (
    <div>
      <h1>Items</h1>
      <ul>
        {items.map(item => (
          <li key={item.id}>{item.name}: {item.description}</li>
        ))}
      </ul>
    </div>
  );
};

export default App;
```

## Sample Data
```csv
username,password
testuser,password123
```

## Evaluation Criteria
- Correctness: Does the API function as expected?
- Security: Are proper authentication and validation mechanisms in place?
- Code Quality: Is the code well-structured and maintainable?
- Error Handling: Are errors handled gracefully in the API?
- Frontend Integration: Does the React app effectively communicate with the API?

## Submission Instructions
Please submit your completed challenge as a ZIP file containing your project folder. Ensure that the structure is maintained and include a README file with instructions for running your application.
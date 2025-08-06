# Lab 2: SQL Injection Prevention

## Overview

This lab demonstrates the difference between vulnerable and secure SQL query handling. You can test SQL Injection attacks and see how parameterized queries prevent them.

## How to Run

**No installation required!** This is a standalone HTML file.

1. **Open the file**
   - Simply double-click `index.html` or open it in any web browser
   - Or drag and drop the file into your browser window

2. **Start testing immediately**
   - The lab is ready to use as soon as the page loads

## How to Test

### Sample Users in Database
- alice / alice@example.com
- bob / bob@example.com
- charlie / charlie@example.com
- admin / admin@example.com
- test / test@example.com

### Test Cases

#### 1. **Normal Search**
Try searching for valid usernames:
```
alice
bob
admin
```

#### 2. **SQL Injection Attacks**
Try these SQL injection payloads:

**Basic SQL Injection:**
```
' OR 1=1 --
```

**Union Attack:**
```
' UNION SELECT * FROM users --
```

**Comment Attack:**
```
'/*
```

**Boolean Attack:**
```
' OR '1'='1
```

**Drop Table Attack:**
```
'; DROP TABLE users; --
```

## Expected Results

### Vulnerable Search (❌)
- **Normal search**: Works as expected
- **SQL Injection**: Returns ALL users from database
- **Shows**: The dangerous SQL query being constructed
- **Risk**: Exposes sensitive data

### Secure Search (✅)
- **Normal search**: Works as expected
- **SQL Injection**: Returns no results (attack blocked)
- **Shows**: Parameterized query with safe parameter binding
- **Protection**: Prevents unauthorized data access

## How It Works

### Vulnerable Search Simulation
```javascript
// Simulates dangerous string concatenation
const query = `SELECT * FROM users WHERE username = '${username}'`;
```

### Secure Search Simulation
```javascript
// Simulates parameterized queries
const query = "SELECT * FROM users WHERE username = ?";
// Parameter is safely bound: '${username}'
```

## Learning Objectives

- Understand what SQL Injection is
- See the difference between vulnerable and secure code
- Learn to always use parameterized queries
- Recognize dangerous SQL query construction patterns

## Security Benefits

- **Prevents Data Breaches**: Stops unauthorized access to database
- **Protects Sensitive Data**: Keeps user information secure
- **Maintains Data Integrity**: Prevents malicious data manipulation
- **Follows Best Practices**: Uses industry-standard security measures

## Technical Details

This lab uses:
- **Vanilla JavaScript**: No frameworks or libraries required
- **Mock Database**: Simulated database with sample users
- **SQL Query Simulation**: Shows how queries are constructed
- **Client-side Logic**: Demonstrates security concepts without server setup
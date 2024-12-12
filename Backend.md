This page will detail how the backend of our app was created.

## Basic Intro
Our backend was created using Flask and python to ensure a simple, scalable, and efficient backend that can serve the frontends needs while connecting to the database. We used Flask blueprints and connected to the database to create various routes that can be called. After these routes were created, this backend was deployed to Render, a deployment platform so that the frontend can call it for its various functionalities. Overall, the backend can be divided into three sections: core functionality (ordering), analytics (manager interface commands), and authentication. These three sections encompass the core functionality that the backend provides.

## Backend Organization and Overview
```
project-3-team-3c/  
│  
├── backend/  
│   ├── __init__.py          # Initialize the backend package and create the app  
│   ├── connection.py        # Database connection logic  
│   ├── views/               # API endpoints (CRUD operations)  
│   │   ├── __init__.py  
│   │   ├── employees.py     # Employee-related endpoints  
│   │   ├── ingredients.py    # Ingredient-related endpoints  
│   │   └── ...  
│   ├── services/            # Business logic and complex operations (yet to implement)  
│   │   ├── __init__.py  
│   │   └── ...  
│   └── config/              # Configuration settings (creating environment variable, etc.)  
│       └── settings.py  
├── .env                     # Environment variables  
└── app.py                # Entry point to run the app  
```
-----
## auth

### Overview

This module provides an authentication endpoint for retrieving user access levels using JSON Web Tokens (JWT) from Google OAuth.

### Endpoint: `/get-scope`

### Method
`GET`

### Parameters

| Parameter | Type   | Required | Description                                     |
|-----------|--------|----------|-------------------------------------------------|
| `token`   | string | Yes      | JWT token obtained from Google OAuth            |

### Access Levels

- `E`: Employee
- `M`: Manager
- `EM`: Employee and Manager

### Responses

#### Success Response
- **Code:** 200 OK
- **Content:** User's access level

#### Error Responses
- **Code:** 404 Bad Request
  - Returned when no token is provided
- **Code:** 500 Internal Server Error
  - Returned when there's an issue verifying the user's access level

### Example Request
```
GET /get-scope?token=<google_oauth_jwt_token>
```

### Example Success Response
```json
"E"
```

### Dependencies
- Flask
- PyJWT
- Database connection
-----
## employees

## Overview

This module provides RESTful API endpoints for managing employee records, including retrieving, updating, creating, and deactivating employees.

### Endpoints

### 1. Get Employees
- **URL:** `/get-employees`
- **Method:** `GET`
- **Description:** Retrieves all active employees from the database
- **Response:**
  - **Success (200):** JSON array of employees
  - Each employee includes:
    - `employee_name`
    - `hourly_salary`
    - `active_employee`
- **Note:** Excludes 'CUSTOMER_KIOSK' entry

### 2. Update Employee Salary
- **URL:** `/update-employees`
- **Method:** `PUT`
- **Request Body:**
  ```json
  {
    "employee_name": "string",
    "hourly_salary": "number"
  }
  ```
- **Responses:**
  - **Success (200):** Salary updated
  - **Error (400):** Missing required parameters
  - **Error (404):** Employee not found

### 3. Create Employee
- **URL:** `/create-employees`
- **Method:** `POST`
- **Request Body:**
  ```json
  {
    "employee_name": "string",
    "hourly_salary": "number"
  }
  ```
- **Responses:**
  - **Success (200):** Employee created
  - **Error (400):** Missing required parameters
  - **Error (404):** Creation error

### 4. Deactivate Employee
- **URL:** `/fire-employees`
- **Method:** `PUT`
- **Request Body:**
  ```json
  {
    "employee_name": "string"
  }
  ```
- **Responses:**
  - **Success (200):** Employee deactivated
  - **Error (400):** 
    - No employee name provided
    - Attempt to deactivate 'CUSTOMER_KIOSK'
  - **Error (404):** Employee not found

### Dependencies
- Flask
- Database connection

### Error Handling
All endpoints return JSON error responses with:
- `status`: "error"
- `message`: Detailed error description
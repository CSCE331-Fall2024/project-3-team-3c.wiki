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
-----
## Ingredients Order History

### Overview

This module provides a helper method for tracking and recording ingredient orders in the database. It ensures proper validation and logging of ingredient orders.

### Helper Method: `add_record()`

### Method Signature
```python
def add_record(ingredient: str, quantity_ordered: int) -> bool
```

### Parameters
- `ingredient` (string): Name of the ingredient being ordered
- `quantity_ordered` (integer): Number of units of the ingredient ordered

### Validation Checks
1. Ensures both `ingredient` and `quantity_ordered` are provided
2. Validates `quantity_ordered`:
   - Must be a positive value
   - Must be less than or equal to 1000

### Process
1. Verifies the ingredient exists in the `ingredients` table
2. Retrieves the `ingredient_id`
3. Generates a new `ingredients_order_id`
4. Records the order with:
   - `ingredients_order_id`
   - `ingredient_id`
   - Ingredient name
   - Current timestamp
   - Quantity ordered

### Return Values
- `True`: Order successfully recorded
- `False`: Order recording failed (with error logged)

### Requirements
- Database connection
- `ingredients` table with `ingredient_id` and `ingredient_name`
- `ingredients_order_history` table to store order records

### Dependencies
- Flask Blueprint
- Database connection
- datetime module
-----
## Ingredients Module

### Overview

This module provides RESTful API endpoints for managing ingredient inventory, including retrieving, adding, and ordering ingredients.

### Endpoints

### 1. Get Ingredients
- **URL:** `/get-ingredients`
- **Method:** `GET`
- **Description:** Retrieves all ingredients from the database
- **Response:**
  - **Success (200):** JSON array of ingredients
  - Each ingredient includes:
    - `ingredient_name`
    - `quantity`

### 2. Add Ingredient
- **URL:** `/add-ingredients`
- **Method:** `POST`
- **Request Body:**
  ```json
  {
    "ingredient_name": "string"
  }
  ```
- **Responses:**
  - **Success (200):** Ingredient added
  - **Error (400):**
    - Missing ingredient name
    - Ingredient already exists
  - **Error (404):** Input error

### 3. Order Ingredients
- **URL:** `/order-ingredients`
- **Method:** `PUT`
- **Request Body:**
  ```json
  {
    "ingredient_name": "string",
    "quantity": "integer"
  }
  ```
- **Responses:**
  - **Success (200):** Ingredient order processed
  - **Error (400):**
    - Missing or invalid ingredient name
    - Missing or invalid quantity
    - Issue with order record
  - **Error (400):** Ingredient not found in database

### Dependencies
- Flask
- Database connection
- `ingredients_order_history` module (for order tracking)

### Order Process
- Updates ingredient quantity in `ingredients` table
- Logs order details in `ingredients_order_history`

### Error Handling
All endpoints return JSON error responses with:
- `status`: "error"
- `message`: Detailed error description
-----
## Items-Ingredients

### Overview

This module provides functionality for mapping ingredients to items in the database, with support for both endpoint and internal (helper function) usage.

### Helper Method: `add_mapping()`

### Method Signature
```python
def add_mapping(
    item_name: str = None, 
    ingredient_name: str = None, 
    internal: bool = False
) -> Union[Response, bool]
```

### Parameters
- `item_name` (string): Name of the item to be mapped
- `ingredient_name` (string): Name of the ingredient to be mapped
- `internal` (boolean): 
  - `False` (default): Operates as an endpoint
  - `True`: Operates as a helper function

### Functionality
1. Validates input parameters
2. Checks existence of item and ingredient in respective database tables
3. Retrieves corresponding `item_id` and `ingredient_id`
4. Creates a mapping in the `items_ingredients` table

### Modes of Operation
#### Endpoint Mode (`internal=False`)
- Accepts JSON request body
- Returns HTTP responses
  - **Success (200):** Mapping created
  - **Error (400):** Missing parameters
  - **Error (404):** Item or ingredient not found
  - **Error (500):** Internal server error

#### Helper Function Mode (`internal=True`)
- Accepts direct string parameters
- Returns boolean
  - `True`: Mapping successful
  - `False`: Mapping failed

### Request Body (Endpoint Mode)
```json
{
  "item_name": "string",
  "ingredient_name": "string"
}
```

### Database Requirements
- `ingredients` table with `ingredient_id` and `ingredient_name`
- `items` table with `item_id` and `item_name`
- `items_ingredients` table to store mappings

### Dependencies
- Flask Blueprint
- Database connection

### Error Handling
- Comprehensive input validation
- Checks for existing items and ingredients
- Provides informative error messages

### Use Cases
- Associating ingredients with menu items
- Tracking ingredient usage in recipes
-----
## Items Order History

### Overview

This module provides a helper method for tracking and recording item production in the database. It ensures proper validation and logging of item orders made.

### Helper Method: `add_record()`

### Method Signature
```python
def add_record(item: str, quantity_made: int) -> bool
```

### Parameters
- `item` (string): Name of the menu item being produced
- `quantity_made` (integer): Number of units of the menu item made

### Validation Checks
1. Validates `quantity_made`:
   - Must be a positive value
   - Must be less than or equal to 1000

### Process
1. Verifies the item exists in the `items` table
2. Retrieves the `item_id`
3. Generates a new `item_order_id`
4. Records the production with:
   - `item_order_id`
   - `item_id`
   - Item name
   - Current timestamp
   - Quantity made

### Return Values
- `True`: Production record successfully recorded
- `False`: Record recording failed (with error logged)

### Requirements
- Database connection
- `items` table with `item_id` and `item_name`
- `items_order_history` table to store production records

### Dependencies
- Flask Blueprint
- Database connection
- datetime module

### Error Handling
- Validates quantity range
- Checks item existence in database
- Logs detailed error messages
-----
## Items

### Overview

This module provides comprehensive RESTful API endpoints for managing menu items, including retrieval, creation, deletion, and production tracking.

### Endpoints

### 1. Get All Items
- **URL:** `/get-all-items`
- **Method:** `GET`
- **Description:** Retrieves all active items
- **Response:** 
  - `item_name`
  - `item_type`
  - `calories`
  - `protein`
  - `allergens`

### 2. Get Items Quantity
- **URL:** `/get-all-items-quantity`
- **Method:** `GET`
- **Description:** Retrieves quantity of all active items
- **Response:**
  - `item_name`
  - `item_type`
  - `quantity`

### 3. Get Item Names
- **URL:** `/get-item`
- **Method:** `GET`
- **Description:** Retrieves names and types of active items
- **Response:**
  - `item_name`
  - `item_type`

### 4. Add Item
- **URL:** `/add-item`
- **Method:** `POST`
- **Request Body:**
  ```json
  {
    "item_name": "string",
    "item_type": "string",
    "ingredients": ["string"]
  }
  ```
- **Validations:**
  - Item type must be in `ITEM_TYPES`
  - All ingredients must exist in database
- **Response:**
  - Success (200)
  - Error (400): Invalid input
  - Error (404): Ingredient not found

### 5. Delete Item
- **URL:** `/delete-item`
- **Method:** `DELETE`
- **Request Body:**
  ```json
  {
    "item_name": "string"
  }
  ```
- **Description:** Sets item's `active_item` to `false`
- **Responses:**
  - Success (200)
  - Error (400): Item not found

### 6. Make Items
- **URL:** `/make-items`
- **Method:** `PUT`
- **Request Body:**
  ```json
  {
    "item_name": "string",
    "quantity": "integer"
  }
  ```
- **Description:** 
  - Increases item quantity
  - Records production in order history
- **Responses:**
  - Success (200)
  - Error (400): Invalid input or item not found

### Dependencies
- Flask Blueprint
- Database connection
- `items_ingredients.add_mapping()`
- `items_order_history.add_record()`

### Error Handling
- Comprehensive input validation
- Informative error messages
- Maintains data integrity

### Additional Notes
- Uses transaction management
- Supports active/inactive item tracking
-----
### Menu Item Prices

### Overview
The Menu Item Prices module provides RESTful API endpoints for managing and retrieving menu item prices. It uses Flask Blueprint for routing and connects to a database to fetch and update menu item information.

### Dependencies
- Flask
- Database connection 

### Endpoints

### 1. Get All Menu Items
- **URL:** `/get-menu-items`
- **Method:** `GET`
- **Description:** Retrieves all menu items with their names, prices, and descriptions
- **Response:**
  ```json
  [
    {
      "menu_item_name": "string",
      "menu_item_price": "decimal",
      "menu_item_description": "string"
    }
  ]
  ```
- **Success Code:** 200
- **Error Code:** 500

### 2. Get Menu Item Prices
- **URL:** `/get-menu-item-prices`
- **Method:** `GET`
- **Description:** Retrieves all menu items with their names and prices
- **Response:**
  ```json
  [
    {
      "menu_item_name": "string",
      "menu_item_price": "decimal"
    }
  ]
  ```
- **Success Code:** 200
- **Error Code:** 500

### 3. Update Menu Item Prices
- **URL:** `/update-menu-item-prices`
- **Method:** `PUT`
- **Description:** Updates the price of a specific menu item
- **Request Body:**
  ```json
  {
    "menu_item": "string",
    "price": "decimal"
  }
  ```
- **Validations:**
  - Both `menu_item` and `price` are required
- **Responses:**
  - Success (200): Price updated successfully
  - Error (400): Missing required parameters
  - Error (404): Menu item not found
  - Error (500): Server error

### Error Handling
- Comprehensive error catching for database operations
- Detailed error messages returned as JSON
- Logging of errors to console

- Consider adding authentication and authorization
-----
## Order Items Module

### Overview
The Order Items module provides helper functions for adding order items to the `order_items` table. It uses a Flask Blueprint for routing and connects to a database to insert order item data.

### Dependencies
- Flask
- Database connection

### Endpoints

This module doesn't expose any RESTful API endpoints directly, but it defines a helper function `add_order_item` for inserting data into the database.

### Helper Function

### 1. Add Order Item
- **Function Name:** `add_order_item`
- **Description:** Adds an item to the `order_items` table.
- **Parameters:**
  - `order_id`: The ID of the order.
  - `employee_id`: The ID of the employee who placed the order.
  - `price`: The price of the menu item ordered.
  - `order_date`: The date when the order was placed.
- **Return Value:**
  - **Success:** The ID of the inserted order item.
  - **Error:** Returns a string with the error message if an error occurs during the database operation.
- **Error Handling:**
  - Catches and logs exceptions during the database operation.
  - Returns an error message with details if the insertion fails.

---
## Order Sub Items Module

### Overview
The Order Sub Items module provides a helper function for adding sub-items to the `order_sub_items` table. It uses a Flask Blueprint for routing and connects to a database to insert order sub-item data.

### Dependencies
- Flask
- Database connection

### Endpoints

This module doesn't expose any RESTful API endpoints directly, but it defines a helper function `add_order_sub_item` for inserting data into the database.

### Helper Function

### 1. Add Order Sub Item
- **Function Name:** `add_order_sub_item`
- **Description:** Adds a sub-item to the `order_sub_items` table.
- **Parameters:**
  - `order_item_id`: The ID of the order item.
  - `order_id`: The ID of the order.
  - `item_id`: The ID of the individual item.
  - `employee_id`: The ID of the employee who placed the sub-item.
  - `order_date`: The date when the sub-item was placed.
- **Return Value:**
  - **Success:** Returns `True` if the sub-item was added successfully.
  - **Error:** Returns `False` if the insertion fails.
- **Error Handling:**
  - Catches and logs exceptions during the database operation.
  - Returns an error message with details if the insertion fails.
---
## Order

### Overview
The Menu Order API module provides a RESTful API endpoint for placing orders, which includes populating multiple tables such as orders, order-items, and order-sub-items. It supports both customer and employee orders and handles various validations and database operations.

### Dependencies
- Flask
- Database connection

### Endpoints

### 1. Place Order
- **URL:** `/place-order`
- **Method:** `POST`
- **Description:** Places an order, adding the order to the `orders`, `order-items`, and `order_sub_items` tables.
- **Request Body:**
  - `employee_name`: Optional - The name of the employee placing the order.
  - `customer_name`: Required - The name of the customer placing the order.
  - `total_price`: Required - The total price of the order.
  - `prices`: Required - An array of prices for each item in the order.
  - `sub_items`: Required - A 2D array representing all items and their sub-items.

- **Validations:**
  - `employee_name`: Optional but must be a string if provided.
  - `customer_name`: Required and must be a string.
  - `total_price`: Required and must be a float or integer.
  - `prices`: Required and must be a list of decimals.
  - `sub_items`: Required and must be a 2D array of strings.

- **Response:**
  - **Success (200):** Returns a status of "successful".
  - **Error (400):** Returns a status of "error" with a message explaining the issue.
  - **Error (500):** Returns a status of "error" with a message describing the server issue.

- **Error Codes:**
  - `400`: Bad request (e.g., missing or invalid parameters).
  - `500`: Internal server error.

### Error Handling
- Comprehensive error handling for database operations, with specific error messages.
- Detailed error responses returned as status and message.
- Errors are logged to the console for debugging purposes.
----
## Reports API

### Overview
The Reports API provides various endpoints for generating sales and usage reports, offering insights into sales by hour, day, product usage, and other statistics.

### Endpoints

### 1. X Report
- **URL:** `/x-report`
- **Method:** `GET`
- **Description:** Provides sales per hour for the current day of operation, with data aggregated for each hour from 10 AM to 7 PM.
- **Response:**
  - Returns a JSON object mapping each hour to the total sales performed during that hour.
  
### 2. Z Report
- **URL:** `/z-report`
- **Method:** `GET`
- **Description:** Generates a report of the total sales in dollars for the current day.
- **Response:**
  - Returns the total sales value in dollars for the current day.

### 3. Sales Report
- **URL:** `/sales-report`
- **Method:** `GET`
- **Description:** Generates a report of all items and their sales within a given start and end date.
- **Parameters:**
  - `start_date`: Required (format: `YYYY-MM-DD`).
  - `end_date`: Required (format: `YYYY-MM-DD`).
- **Response:**
  - Returns a list of items and their respective total sales during the given date range.

### 4. Insights Report
- **URL:** `/insights-report`
- **Method:** `GET`
- **Description:** Generates a report of key insights for a particular month.
- **Parameters:**
  - `month`: Required. Can be a string (e.g., "January", "February") or an integer (e.g., 1 for January, 2 for February).
- **Response:**
  - Returns insights including the top and worst selling day, total sales for those days, the top selling item for the month, and total sales for the month.

### 5. Product Usage Map
- **URL:** `/product-usage-map`
- **Method:** `GET`
- **Description:** Outputs a map of all ingredients and their usage within a given time period.
- **Parameters:**
  - `start_date`: Required (format: `YYYY-MM-DD`).
  - `end_date`: Required (format: `YYYY-MM-DD`).
- **Response:**
  - Returns a map of ingredients and their respective usage quantities during the given date range.
  
### Error Handling
- **400**: Bad request (e.g., missing or invalid parameters).
- **500**: Internal server error.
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
## Order Items

### Overview
This module provides functionalities related to managing order items within a system, likely connected to an order management system. It utilizes Flask Blueprints for modularity and connects to a database through a connection established elsewhere (presumably in connection.py).

##Function:

add_order_item(order_id, employee_id, price, order_date):
Purpose: Adds a new entry to the order_items table in the database.
Parameters:
order_id: (integer) The unique identifier for the order this item belongs to.
employee_id: (integer) The unique identifier for the employee who added the item.
price: (float) The price of the individual item.
order_date: (string) The date and time the order was placed (likely in a format compatible with the database).
Returns:
On success: (integer) The newly created order item's unique identifier.
On failure: (string) An error message indicating the issue during database interaction.
Dependencies:

Flask Blueprint: Used for modularizing the functionality within the Flask application.
connection.py: Assumed to provide a connection object to interact with the database.
Error Handling:

The add_order_item function includes basic error handling using a try-except block. In case of any exception during database interaction, it returns an error message along with the raised exception details.

Additional Notes:

A debugging print statement (print("running order_items.py")) is included, likely for development purposes. It's recommended to remove this in production environments.
Further Considerations:

The provided code snippet doesn't show how potential data validation is handled before insertion. It's essential to ensure data integrity by validating input parameters before using them in database queries.
Transaction management might be necessary depending on the broader system logic to ensure data consistency across multiple tables during order creation.
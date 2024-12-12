# Manager Interface

This wiki provides documentation for the Panda Express Manager Interface. Here you can find information about the different functionalities and how to use them.

*   [Menu & Pricing](#menu--pricing)
*   [Employee & Inventory](#employee--inventory)
*   [Analytics & Inquiries](#analytics--inquiries)

## Menu & Pricing

This section explains how to manage the menu items and their pricing.

**Menu Management**

*   Adding new menu items
*   Editing existing items
*   Deleting items
*   Tracking inventory levels

**Pricing**

*   Editing menu item prices

### Adding New Menu Items

*   Navigate to the "Menu & Pricing" tab.
*   In the "New item name" field, enter the name of the new item.
*   Select the appropriate item type from the dropdown menu.
*   Enter the ingredients, separated by commas, in the "Ingredients" field.
*   Click the "Add Item" button.
*   The `handleAddItem` function in `MenuManagement.js` sends a POST request to the `/items/add-item` endpoint to add the new item to the database. [cite: 17, 18] The function also updates the `menuItems` state to reflect the change. [cite: 17, 18]

### Editing Existing Menu Items

*   The menu items and their details are displayed in a table.
*   The "Units" column indicates the current inventory level of each item, highlighted with different colors to indicate low stock levels.
*   To replenish the stock of an item, click the "Cook More" button in the corresponding row. This will add 50 units to the item's inventory.
*   The `handleCookMore` function in `MenuManagement.js` sends a PUT request to the `/items/make-items` endpoint to update the inventory level of the selected item. [cite: 14, 15] The function also updates the `menuItems` state to reflect the change. [cite: 14, 15]

### Deleting Menu Items

*   To delete an item from the menu, click the "Delete" button in the corresponding row.
*   The `handleDeleteItem` function in `MenuManagement.js` sends a DELETE request to the `/items/delete-item` endpoint to remove the selected item from the database. [cite: 19] The function also updates the `menuItems` state to reflect the change. [cite: 19]

### Tracking Inventory Levels

*   The "Units" column in the menu items table provides an overview of the current inventory levels.
*   Colors are used to highlight items with low stock:
    *   Red: Less than 20 units
    *   Green: 20 units or more
*   The `getColor` function in `MenuManagement.js` determines the background color of the "Units" column based on the inventory level of the item. [cite: 13]

**Pricing**

### Editing Menu Item Prices

*   Navigate to the "Pricing" tab.
*   The menu items and their prices are displayed in a table.
*   To edit the price of an item, click the "Edit" button in the corresponding row.
*   Enter the new price in the input field that appears and click "Save" or press Enter to confirm the change.
*   The `handleEdit` function in `Pricing.js` sets the `isEditing` state to the index of the selected item, which triggers the display of an input field for editing the price. [cite: 30]
*   The `handleSave` function sends a PUT request to the `/menu-item-prices/update-menu-item-prices` endpoint to update the price of the selected item in the database. [cite: 31] The function also resets the `isEditing` state to `null`, which hides the input field. [cite: 31]

## Employee & Inventory

This section explains how to manage employee data and inventory levels.

**Employee Management**

*   Adding new employees
*   Editing employee information
*   Removing employees

**Inventory Management**

*   Tracking inventory levels
*   Reordering supplies

### Adding New Employees

*   Navigate to the "Employee & Inventory" tab and then select the "Employee Management" section.
*   Click the "Add Employee" button.
*   Enter the employee's name and hourly wage in the modal that appears.
*   Click the "Add" button to add the employee to the system.
*   The `handleAddEmployee` function in `EmployeeManagement.js` sends a PUT request to the `/employees/create-employees` endpoint to add the new employee to the database. [cite: 47] The function also updates the `employees` state to reflect the change. [cite: 47]

### Editing Employee Information

*   The employees and their details are displayed in a table.
*   To edit an employee's wage, click the "Edit" button in the corresponding row.
*   Enter the new wage in the input field that appears.
*   Click the "Save" button to confirm the change.
*   The `handleEdit` function in `EmployeeManagement.js` sets the `isEditing` state to the index of the selected employee, which triggers the display of an input field for editing the wage. [cite: 43]
*   The `handleSave` function sends a PUT request to the `/employees/update-employees` endpoint to update the wage of the selected employee in the database. [cite: 44] The function also resets the `isEditing` state to `null`, which hides the input field. [cite: 44]

### Removing Employees

*   To remove an employee from the system, click the "Remove" button in the corresponding row.
*   The `handleRemove` function in `EmployeeManagement.js` sends a PUT request to the `/employees/fire-employees` endpoint to remove the selected employee from the database. [cite: 45] The function also updates the `employees` state to reflect the change. [cite: 45]

### Tracking Inventory Levels

*   Navigate to the "Inventory Management" section.
*   The ingredients and their quantities are displayed in a table.
*   Colors are used to highlight items with low stock:
    *   Red: Less than 30 units
    *   Yellow: Between 30 and 50 units
    *   Green: More than 50 units
*   The `getColor` function in `Inventory Management.js` determines the background color of the "Quantity" column based on the inventory level of the ingredient. [cite: 58, 59]

### Reordering Supplies

*   To reorder supplies, enter the desired quantity in the "Order Quantity" column for each ingredient.
*   Click the "Place Order" button to submit the order.
*   The inventory levels will be updated automatically once the order is placed.
*   The `handlePlaceOrder` function in `Inventory Management.js` sends a PUT request to the `/ingredients/order-ingredients` endpoint for each ingredient with a non-zero order quantity. [cite: 62, 63] The function also updates the `items` state to reflect the change. [cite: 62, 63]

## Analytics & Inquiries

This section provides information about accessing and analyzing store data.

**Sales Reports**

*   Viewing daily, weekly, and monthly sales reports

**Customer Inquiries**

*   Managing customer inquiries and feedback

### Viewing Sales Reports

*   Navigate to the "Analytics & Inquiries" tab and then select the "Analytics" section.
*   Select the desired time window from the dropdown menu:
    *   Last Week
    *   Last Month
    *   Custom Date Range (requires entering specific start and end dates)
*   Click the "Apply Filter" button to generate the sales report.
*   The report includes two bar charts:
    *   Item Sales: Shows the total number of each item sold during the selected time period.
    *   Inventory Usage: Shows the usage of each ingredient during the selected time period.
*   The `fetchData` function in `Analytics.js` fetches the sales and inventory usage data from the `/reports/sales-report` and `/reports/product-usage-map` endpoints, respectively. [cite: 85] The function then updates the `salesData` and `usageData` states, which are used to render the bar charts. [cite: 85]

### Customer Inquiries

*   Navigate to the "Insights" section.
*   Select the desired month from the dropdown menu.
*   Click the "Apply Filter" button to generate the insights report.
*   The report includes information such as:
    *   Top selling day
    *   Top selling item for the month
    *   Total sales for the month
    *   Total sales for the top selling day
    *   Total sales for the worst selling day
    *   Worst selling day
*   The `handleInquiry` function in `Insights.js` fetches the insights report data from the `/reports/insights-report` endpoint. [cite: 100, 101] The function then updates the `reportData` state, which is used to display the report. [cite: 100, 101]

### X Report

*   Click the "Fetch X Report" button to generate the X report.
*   The report shows the total sales for each hour of the current day.
*   The `fetchXReport` function in `Insights.js` fetches the X report data from the `/reports/x-report` endpoint. [cite: 103] The function then updates the `xReportData` state, which is used to display the report. [cite: 103]

### Z Report

*   Click the "Fetch Z Report" button to generate the Z report.
*   The report shows the total sales for the current day.
*   The `fetchZReport` function in `Insights.js` fetches the Z report data from the `/reports/z-report` endpoint. [cite: 105] The function then updates the `zReportData` state, which is used to display the report. [cite: 105]
### Directory is client/app/Cashier/page.tsx
---
## `Cashier Page` Component

The `Page` component is a comprehensive order management interface that allows users to select menu items, add them to an order, assign the order to an employee, and submit the order. This component is built using React and Chakra UI, and it interacts with a backend API to fetch data and place orders.

### State Management

The component uses the following state variables:
- **menuPrices**: An object mapping item names to their prices.
- **order**: An array of `OrderItem` objects representing the current order.
- **type**: The currently selected type of menu item.
- **employees**: An array of employees fetched from the backend.
- **selectedEmployee**: The name of the selected employee.
- **customerName**: The name of the customer placing the order.
- **currentItem**: An object representing the item currently being configured for the order.

### Hooks

- **useEffect**: 
  - Fetches menu item prices and active employees when the component mounts.

### Functions

- **handleTypeChange**: Updates the selected type and resets the current item configuration.
- **handleSelectEntree**: Adds an entree to the current item, ensuring it meets the requirements.
- **handleSelectSide**: Adds a side to the current item, ensuring it meets the requirements.
- **handleSelectDrink**: Adds a drink to the current item if none is already selected.
- **handleSelectAppetizer**: Adds an appetizer to the current item if none is already selected.
- **addItem**: Validates and adds the current item to the order.
- **resetCurrentItem**: Resets the current item configuration.
- **handleRemoveFromOrder**: Decreases the quantity or removes an item from the order.
- **handleSubmitOrder**: Validates and submits the order to the backend.

### Props

None. This is a standalone component.

### Example Usage

This component is typically used as part of a larger application, embedded in a specific route or page.

### Functionality

- **Fetch Data**: Retrieves menu item prices and active employees from the backend API.
- **Add Items**: Allows users to configure and add items to their order.
- **Remove Items**: Allows users to remove items from their order.
- **Submit Order**: Validates and submits the order, including employee and customer details.

### Styling

- The component uses Chakra UI for styling, including `Box`, `Flex`, `Button`, `Grid`, `GridItem`, `Select`, `Input`, and `useToast`.
- Styling is applied to create a responsive and user-friendly interface.

---

This documentation provides an overview of the `Page` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
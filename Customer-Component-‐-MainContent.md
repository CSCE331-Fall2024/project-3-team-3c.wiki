Here's the documentation for the `MainContent` component in your React project:

---

## `MainContent` Component

The `MainContent` component is the core part of a customer ordering interface, allowing users to select entrees, appetizers, and drinks, and add them to their order. It uses React, Chakra UI for styling, and Redux for state management. The component also fetches menu prices from an API.

### State Management

The component interacts with the Redux store to manage the current selection and order state.

### Local State

- **menuPrices**: A record mapping item names to their prices.
- **loading**: A boolean indicating if the menu prices are being loaded.
- **error**: A string to hold any error message encountered during the fetch operation.

### Selectors

- **selectedCategory**: Selects the currently selected category from the Redux store.
- **currentSelection**: Selects the current item selection from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **useToast**: Displays toast notifications.
- **calculatePrice**: Calculates the price of the selected item based on the current selection and fetched menu prices.
- **handleAddToOrder**: Adds the selected items to the order and resets the current selections.

### API Interaction

- **fetchMenuPrices**: Fetches the menu item prices from an external API and updates the local state.

### Example Usage

This component is typically used within a parent component or page that handles the overall customer ordering process.

```jsx
import React from 'react';
import MainContent from './MainContent';

const OrderPage = () => {
  return (
    <div>
      <MainContent />
    </div>
  );
};

export default OrderPage;
```

### Functionality

- **Category Selection**: Renders the appropriate item selection component (EntreeSizeSelector, AppetizerSelector, or DrinkSelector) based on the selected category.
- **Price Calculation**: Calculates the price of the selected items.
- **Add to Order**: Adds the selected items to the order and resets the current selections.
- **Loading and Error States**: Displays a spinner while loading menu prices and shows an error message if the fetch operation fails.

### Conditional Rendering

- Renders different item selection components based on the selected category.
- Displays a "Select a category" message if no category is selected.

### Styling

- The component uses Chakra UI for styling, including the `Box`, `Text`, `Button`, and `Spinner` components.
- Positions the "Add to Order" button at the bottom right corner of the viewport.

### Redux Actions

- **addItemToCart**: Adds an item to the cart in the Redux store.
- **resetSelections**: Resets the current item selections in the Redux store.

---

This documentation provides an overview of the `MainContent` component's purpose, state management, functions, example usage, functionality, styling, and Redux actions. If you need any further details or adjustments, feel free to ask!
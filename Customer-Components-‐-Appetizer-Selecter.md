### Directory is client/app/Customer/components

---

## `AppetizerSelector` Component

The `AppetizerSelector` component is used to display a selection of appetizer items, allowing users to select and adjust quantities. It utilizes React, Chakra UI for layout and styling, and Redux for state management.

### Props

This component does not accept any props directly as it uses Redux for state management.

### State Management

The component interacts with the Redux store to manage appetizer items and their quantities.

### Selectors

- **items**: Selects the list of items from the Redux store.
- **appetizerQuantities**: Selects the quantities of selected appetizers from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **setAppetizerQuantity**: Action to set the quantity of a specific appetizer item.

### Derived Data

- **appetizerList**: Filters the items to get only appetizers.

### Example Usage

This component is typically used within a parent component that handles overall state and interactions, such as a menu or order page.

### Functionality

- **Grid Layout**: Displays the appetizer items in a responsive grid layout that adjusts based on screen size.
- **ItemCard**: Uses the `ItemCard` component to display each appetizer item with its name, image, type, and quantity controls.
- **Quantity Control**: Enables users to increment or decrement the quantity of each appetizer item. There are no limits set for the quantity of appetizers.

### Styling

- The component uses Chakra UI for styling, including the `Box`, `Text`, and `Grid` components.
- Adjusts the number of columns based on the screen size (`base`, `md`, `lg`).

### Redux Actions

- **setAppetizerQuantity**: Updates the quantity of a specific appetizer item in the Redux store.

---

This documentation provides an overview of the `AppetizerSelector` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
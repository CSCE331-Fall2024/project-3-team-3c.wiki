### client/app/Customer/components/EntreeSelectionComponents

---

## `EntreeOptions` Component

The `EntreeOptions` component is used to display a selection of entree items, allowing users to select and adjust quantities. It utilizes React, Chakra UI for layout and styling, and Redux for state management.

### Props

This component does not accept any props directly as it uses Redux for state management.

### State Management

The component interacts with the Redux store to manage entree items and their quantities.

### Selectors

- **items**: Selects the list of items from the Redux store.
- **entreeQuantities**: Selects the quantities of selected entrees from the Redux store.
- **selectedSize**: Selects the currently selected size from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **setEntreeQuantity**: Action to set the quantity of a specific entree item.

### Derived Data

- **entreeList**: Filters the items to get only entrees.
- **requirements**: Gets the requirements for the selected size.
- **totalEntrees**: Calculates the total number of entrees selected.
- **maxReached**: Checks if the maximum number of entrees has been selected.

### Example Usage

This component is typically used within a parent component that handles overall state and interactions, such as a menu or order page.

### Functionality

- **Grid Layout**: Displays the entree items in a responsive grid layout that adjusts based on screen size.
- **ItemCard**: Uses the `ItemCard` component to display each entree item with its name, image, type, and quantity controls.
- **Quantity Control**: Enables users to increment or decrement the quantity of each entree item. Prevents further increments if the maximum number of entrees has been selected.

### Styling

- The component uses Chakra UI for styling, including the `Grid` component for layout.
- Adjusts the number of columns based on the screen size (`base`, `md`, `lg`).

### Redux Actions

- **setEntreeQuantity**: Updates the quantity of a specific entree item in the Redux store.

Here's the documentation for the `SideOptions` component in your React project:

---

## `SideOptions` Component

The `SideOptions` component is used to display a selection of side items, allowing users to select and adjust quantities. It utilizes React, Chakra UI for layout and styling, and Redux for state management.

### Props

This component does not accept any props directly as it uses Redux for state management.

### State Management

The component interacts with the Redux store to manage side items and their quantities.

### Selectors

- **sideQuantities**: Selects the quantities of selected sides from the Redux store.
- **selectedSize**: Selects the currently selected size from the Redux store.
- **items**: Selects the list of items from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **setSideQuantity**: Action to set the quantity of a specific side item.

### Derived Data

- **sideList**: Filters the items to get only sides.
- **requirements**: Gets the requirements for the selected size.
- **totalSides**: Calculates the total number of sides selected.
- **maxSidesReached**: Checks if the maximum number of sides has been selected.

### Example Usage

This component is typically used within a parent component that handles overall state and interactions, such as a menu or order page.

### Functionality

- **Grid Layout**: Displays the side items in a responsive grid layout that adjusts based on screen size.
- **ItemCard**: Uses the `ItemCard` component to display each side item with its name, image, type, and quantity controls.
- **Quantity Control**: Enables users to increment or decrement the quantity of each side item. Prevents further increments if the maximum number of sides has been selected.

### Styling

- The component uses Chakra UI for styling, including the `Grid` component for layout.
- Adjusts the number of columns based on the screen size (`base`, `md`, `lg`).

### Redux Actions

- **setSideQuantity**: Updates the quantity of a specific side item in the Redux store.

---

This documentation provides an overview of the `EntreeSelectionComponents` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!


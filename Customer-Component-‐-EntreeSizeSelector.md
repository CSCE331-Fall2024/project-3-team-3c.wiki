Here's the documentation for the `EntreeSizeSelector` component in your React project:

---

## `EntreeSizeSelector` Component

The `EntreeSizeSelector` component allows users to select an entree size, and then select the appropriate number of entrees and sides based on the selected size. It uses React, Chakra UI for layout and styling, and Redux for state management.

### Props

This component does not accept any props directly as it uses Redux for state management.

### State Management

The component interacts with the Redux store to manage the selected size and quantities of entrees and sides.

### Selectors

- **selectedSize**: Selects the currently selected entree size from the Redux store.
- **entreeQuantities**: Selects the quantities of selected entrees from the Redux store.
- **sideQuantities**: Selects the quantities of selected sides from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **setSelectedSize**: Action to set the selected entree size.
- **setEntreeQuantity**: Action to set the quantity of a specific entree item.
- **setSideQuantity**: Action to set the quantity of a specific side item.
- **resetSelections**: Action to reset all current selections.

### Derived Data

- **entreeSizes**: An array of entree size options, each with a name, number of sides, and number of entrees.

### Example Usage

This component is typically used within a parent component that handles overall state and interactions, such as a menu or order page.

### Functionality

- **Size Selection**: Displays a grid of entree size options for the user to select from. When a size is selected, the component updates the selected size in the Redux store and initializes the quantities of entrees and sides based on the selected size.
- **Entree and Side Selection**: After selecting a size, the user can select the appropriate number of entrees and sides. The component enforces the requirements for the selected size and prevents the user from selecting more items than allowed.

### Styling

- The component uses Chakra UI for styling, including the `Box`, `Text`, `Grid`, `GridItem`, `VStack`, `Button`, and `AspectRatio` components.
- Adjusts the number of columns based on the screen size (`base`, `sm`, `lg`).
- Applies hover and focus styles to enhance the user experience.

### Redux Actions

- **setSelectedSize**: Updates the selected entree size in the Redux store.
- **setEntreeQuantity**: Updates the quantity of a specific entree item in the Redux store.
- **setSideQuantity**: Updates the quantity of a specific side item in the Redux store.
- **resetSelections**: Resets all current item selections in the Redux store.

---

This documentation provides an overview of the `EntreeSizeSelector` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
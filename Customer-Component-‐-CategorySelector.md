Here's the documentation for the `CategorySelector` component in your React project:

---

## `CategorySelector` Component

The `CategorySelector` component provides a user interface for selecting different categories of menu items, such as "Entrees," "Appetizers," and "Drinks." It utilizes React, Chakra UI for layout and styling, and Redux for state management.

### Props

This component does not accept any props directly as it uses Redux for state management.

### State Management

The component interacts with the Redux store to manage the selected category and to reset item selections.

### Selectors

- **selectedCategory**: Selects the currently selected category from the Redux store.

### Functions

- **dispatch**: Dispatches actions to the Redux store.
- **handleCategoryChange**: Dispatches actions to reset current selections and update the selected category.

### Styles and Colors

- **activeBg**: Background color for the active category tab.
- **activeTextColor**: Text color for the active category tab.
- **hoverTextColor**: Text color for buttons on hover.
- **tabBg**: Background color for the tab container.

### Example Usage

This component is typically used within a parent component or page that handles the overall layout and interactions, such as a main menu or order page.

### Functionality

- **Category Buttons**: Displays buttons for each category with interactive styles. When a category button is clicked, it resets the current selections and updates the selected category in the Redux store.
- **Sliding Red Block**: Highlights the currently selected category with a sliding background effect.

### Styling

- The component uses Chakra UI for styling, including `VStack`, `Box`, `Button`, and `Text`.
- Adjusts styles dynamically based on the selected state and user interactions, such as hover and focus.

### Redux Actions

- **selectCategory**: Updates the selected category in the Redux store.
- **resetSelections**: Resets the current item selections in the Redux store.

---

This documentation provides an overview of the `CategorySelector` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
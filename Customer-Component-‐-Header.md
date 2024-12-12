Sure, here's the documentation for the `Header` component in your React project:

---

## `Header` Component

The `Header` component is a customizable header for a customer ordering application. It includes optional back navigation, a title, a cart button, and a Google Translate toggle. This component is built using React, Chakra UI for styling, and Redux for state management.

### Props

| Prop Name       | Type           | Description                                                                                          |
|-----------------|----------------|------------------------------------------------------------------------------------------------------|
| `title`         | `string`       | The title to display in the header. Defaults to "Customer Ordering".                                  |
| `showBackButton`| `boolean`      | Determines whether to show a back button on the left side of the header. Defaults to `false`.         |
| `onBack`        | `function`     | Callback function to handle back button clicks.                                                       |
| `isCartPage`    | `boolean`      | Determines whether the header is displayed on the cart page, thus hiding the cart button. Defaults to `false`. |

### State Management

The component interacts with the Redux store to manage the cart items.

### Selectors

- **cartItems**: Selects the list of items in the cart from the Redux store.

### Functions

- **toggleGoogleTranslate**: Toggles the visibility of the Google Translate element.
- **useRouter**: Utilized for navigation between pages.

### Example Usage

This component is typically used at the top of pages to provide navigation and utility features for the user.

### Functionality

- **Left Section**: Displays either a back button or a logo, depending on the `showBackButton` prop.
- **Title**: Displays the provided title in the center of the header.
- **Right Section**: Includes an icon button to toggle Google Translate and, if not on the cart page, a button to view the cart with a badge showing the item count.
- **Google Translate Element**: Hidden by default, this element can be toggled visible for page translation.

### Styling

- The component uses Chakra UI for styling, including the `Box`, `Heading`, `Button`, `Badge`, `IconButton`, and `Image` components.
- Ensures the header stays above other elements with appropriate `zIndex` values.
- Applies responsive styles and hover effects for interactive elements.

### Redux State

- The `cartItems` array from the Redux store is used to calculate the total number of items in the cart and display it in the cart button badge.

---

This documentation provides an overview of the `Header` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
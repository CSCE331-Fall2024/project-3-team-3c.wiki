### Directory is client/app/Customer/Cart
---

## `Cart Page` Component

The `CartPage` component is used to display the user's cart, allow adjustments to quantities, remove items, and place an order. This component is built using React and Chakra UI, and it interacts with a Redux store to manage cart state.

### State Management

The component uses the following state variables:
- **customerName**: A string representing the name of the customer.
- **hasSubmitted**: A boolean to track if the order has been submitted.

### Hooks

- **useRouter**: For navigation.
- **useDispatch**: To dispatch actions to the Redux store.
- **useSelector**: To select the cart items from the Redux store.
- **useToast**: For displaying toast notifications.

### Functions

- **handleRemove**: Removes an item from the cart by dispatching the `removeItemFromCart` action with the item's ID.
- **handleQuantityChange**: Updates the quantity of an item in the cart by dispatching the `updateCartItem` action with the item's ID and new quantity.
- **calculateTotal**: Calculates the total price of all items in the cart.
- **validateCustomerName**: Validates the customer's name to ensure it contains only letters and spaces.
- **handlePlaceOrder**: Validates the customer name, prepares the order payload, sends it to the backend API, and displays appropriate toast notifications based on the outcome.

### Example Usage

This component is typically used as part of a larger application, embedded in a specific route or page.

### Functionality

- **Header**: Displays a header with the title "My Bag" and a back button.
- **Main Content**: 
  - Displays a button to add more items to the cart.
  - Shows the current order with options to adjust quantities or remove items.
  - Calculates and displays the total price.
  - Provides an input field for the customer name.
  - Includes a button to place the order.

### Styling

- The component uses Chakra UI for styling, including `Box`, `Heading`, `VStack`, `Text`, `HStack`, `Image`, `Button`, `Divider`, `Input`, `FormControl`, `FormLabel`, `FormErrorMessage`, and `useToast`.
- Styling is applied to create a user-friendly and visually appealing interface.

### Redux Actions

- **removeItemFromCart**: Removes an item from the cart.
- **updateCartItem**: Updates the quantity of an item in the cart.
- **resetCart**: Resets the cart after an order is placed.

---

This documentation provides an overview of the `CartPage` component's purpose, state management, functions, and usage. If you need any further details or adjustments, feel free to ask!
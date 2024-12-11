Sure, here's the documentation for the `OrderDisplay` component without the source code:

---

## `OrderDisplay` Component

The `OrderDisplay` component is used to display a list of ordered items, calculate the total cost, and allow users to remove items from the order. It is built using React and Chakra UI for styling.

### Props

| Prop Name           | Type                 | Description                                                  |
|---------------------|----------------------|--------------------------------------------------------------|
| `order`             | `OrderItem[]`        | An array of order items to be displayed.                     |
| `onRemoveFromOrder` | `(itemId: number) => void` | Callback function to handle the removal of an item from the order by its ID. |

### Example Usage

Here is an example of how you might use the `OrderDisplay` component within another component:

```jsx
import React from "react";
import OrderDisplay from "./OrderDisplay";
import { OrderItem } from "../../Types/orderTypes";

const SampleOrder = () => {
  const mockOrder: OrderItem[] = [
    { cartItemId: 1, name: "Chicken Teriyaki", price: 8.99, quantity: 2, entrees: [{ name: "Rice", quantity: 2 }], sides: ["Spring Roll"], drink: "Coke" },
    { cartItemId: 2, name: "Beef Bowl", price: 7.99, quantity: 1, entrees: [{ name: "Beef", quantity: 1 }], sides: ["Salad"], drink: "Sprite" },
  ];

  const handleRemoveFromOrder = (itemId: number) => {
    console.log("Removed from order:", itemId);
  };

  return <OrderDisplay order={mockOrder} onRemoveFromOrder={handleRemoveFromOrder} />;
};

export default SampleOrder;
```

### Props Detail

- **order**: This prop is an array of `OrderItem` objects representing the items in the order.
- **onRemoveFromOrder**: This prop is a function that handles the removal of an item from the order by its `itemId`.

### Functionality

- **Total Calculation**: The component calculates the total price of all items in the order by multiplying each item's price with its quantity and summing up the results.
- **Display Items**: It displays each item in the order with its name, price, and details of entrees, sides, drinks, and appetizers.
- **Remove Item**: A `CloseButton` is provided for each item, allowing the user to remove the item from the order by calling the `onRemoveFromOrder` function with the item's ID.

### Styling

- The component uses Chakra UI for styling, including `VStack`, `Box`, `Text`, `Divider`, and `CloseButton` components.
- It applies various styles such as background color, border, padding, and box shadow to create a visually appealing layout.

---

This should give a clear overview of the `OrderDisplay` component's purpose, usage, and functionality. If you need any further information or adjustments, feel free to ask!
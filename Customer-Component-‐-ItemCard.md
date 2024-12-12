Here's the documentation for the `ItemCard` component in your React project:

---

## `ItemCard` Component

The `ItemCard` component displays an individual item with its image, name, and quantity controls. It also manages the item's selection state and handles incrementing and decrementing quantities. This component uses React and Chakra UI for styling and layout.

### Props

| Prop Name             | Type       | Description                                                             |
|-----------------------|------------|-------------------------------------------------------------------------|
| `item`                | `object`   | The item object containing the item's name, optional image, and optional type. |
| `item.name`           | `string`   | The name of the item.                                                   |
| `item.image`          | `string`   | The URL of the item's image. Optional.                                  |
| `item.type`           | `string`   | The type of the item. Optional.                                         |
| `quantity`            | `number`   | The current quantity of the item.                                       |
| `isIncrementDisabled` | `boolean`  | Boolean flag to disable the increment button.                           |
| `isDisabled`          | `boolean`  | Boolean flag to disable the entire card.                                |
| `onIncrement`         | `function` | Callback function to handle incrementing the item quantity.             |
| `onDecrement`         | `function` | Callback function to handle decrementing the item quantity.             |

### Example Usage

This component can be used within a parent component that handles the overall state and interactions, such as a menu or order page.

```jsx
import React from 'react';
import ItemCard from './ItemCard';

const SampleComponent = () => {
  const handleIncrement = () => {
    // Handle increment action
  };

  const handleDecrement = () => {
    // Handle decrement action
  };

  return (
    <ItemCard
      item={{ name: "Sample Item", image: "/path/to/image.png" }}
      quantity={2}
      isIncrementDisabled={false}
      isDisabled={false}
      onIncrement={handleIncrement}
      onDecrement={handleDecrement}
    />
  );
};

export default SampleComponent;
```

### Functionality

- **Image Display**: Displays the item's image with a fixed aspect ratio. Falls back to a missing image if the image fails to load.
- **Item Name**: Displays the name of the item.
- **Quantity Control**: Allows the user to increment or decrement the quantity of the item. The increment and decrement actions are handled via callbacks.
- **Selection State**: Highlights the card border when the item is selected. Dims the card and disables interactions if the card is disabled.

### Styling

- The component uses Chakra UI for styling, including the `Box`, `AspectRatio`, and `Text` components.
- Applies dynamic styles based on the selection state (`isSelected`) and the disabled state (`isDisabled`).

### Internal State

- **imageError**: A boolean state to handle image loading errors and fall back to a default image if necessary.

---

This documentation provides an overview of the `ItemCard` component's purpose, props, example usage, functionality, styling, and internal state. If you need any further details or adjustments, feel free to ask!
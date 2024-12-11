Here's the documentation for the `TypeSelector` component in your React project:

---

## `TypeSelector` Component

The `TypeSelector` component is a UI element that allows users to select a type of item from a predefined list. It is built using React and Chakra UI for styling.

### Props

| Prop Name      | Type                    | Description                                                              |
|----------------|-------------------------|--------------------------------------------------------------------------|
| `type`         | `string`                | The currently selected type.                                             |
| `onTypeChange` | `(type: string) => void` | Callback function to handle the change of the selected type.             |

### Example Usage

Here is an example of how you might use the `TypeSelector` component within another component:

```jsx
import React, { useState } from "react";
import TypeSelector from "./TypeSelector";

const Menu = () => {
  const [selectedType, setSelectedType] = useState("Bowl");

  const handleTypeChange = (newType) => {
    setSelectedType(newType);
  };

  return (
    <div>
      <TypeSelector type={selectedType} onTypeChange={handleTypeChange} />
      {/* Other components that depend on the selectedType */}
    </div>
  );
};

export default Menu;
```

### Props Detail

- **type**: This prop is a `string` that represents the currently selected type.
- **onTypeChange**: This prop is a function that handles the change of the selected type. It receives the new type as its argument.

### Functionality

- **Type Selection**: The component displays a set of buttons, each representing a different type. The buttons are styled to indicate the currently selected type.
- **Button Click Handling**: When a button is clicked, the `onTypeChange` function is called with the corresponding type, allowing the parent component to update the selected type.

### Styling

- The component uses Chakra UI for styling, specifically the `Button` and `HStack` components.
- The buttons are styled with a `red` color scheme if the type matches the currently selected type, and `gray` otherwise.
- The `HStack` component is used to horizontally align the buttons with spacing and margin at the bottom.

---

This documentation provides a clear overview of the `TypeSelector` component's purpose, usage, and functionality. If you need any further information or adjustments, feel free to ask!
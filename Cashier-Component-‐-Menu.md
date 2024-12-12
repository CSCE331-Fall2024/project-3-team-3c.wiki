### Directory is client/app/Cashier/components
---
## Documentation for `Menu` Component

#### Overview

The `Menu` component is a React functional component designed to display a dynamic menu of food items. It fetches data from a Redux store and filters items based on a selected type. The component categorizes and displays the menu items into sections such as Entrees, Sides, Drinks, and Appetizers. It also allows users to add items to an order using a callback function.

---

#### Props

##### `MenuProps`

The component accepts a single props object of type `MenuProps`:

```typescript
interface MenuProps {
  type: string; // The type of menu to display (e.g., "Bowl", "Plate", "Drink", etc.)
  onAddToOrder: (item: { name: string; id: number; item_type: string }) => void; // Callback for adding an item to the order
}
```

---

#### Redux Integration

1. **State Management**:
   - The component uses `useSelector` to access the `items` slice from the Redux store.
   - It selects `items`, `status`, and `error` from the state:
     ```typescript
     const { items, status, error } = useSelector((state: RootState) => state.items);
     ```

2. **Dispatch Actions**:
   - The `fetchItems` action is dispatched to load items when the component mounts, but only if the current status is `"idle"`:
     ```typescript
     useEffect(() => {
       if (status === "idle") {
         dispatch(fetchItems());
       }
     }, [dispatch, status]);
     ```

---

#### Dynamic Menu Filtering

1. **Menu Items Preparation**:
   - Items are mapped with a unique `id` and transformed to lower-case `item_type` values:
     ```typescript
     const menuItems = items.map((item, index) => ({
       id: index + 1,
       name: item.item_name,
       item_type: item.item_type.toLowerCase(),
     }));
     ```

2. **Filtering Logic**:
   - Items are filtered into categories (`Entrees`, `Sides`, `Drinks`, `Appetizers`) based on the selected `type`:
     ```typescript
     const filteredEntrees = menuItems.filter(
       (item) =>
         item.item_type === "entree" &&
         (type === "Bowl" || type === "Plate" || type === "Bigger Plate" || type === "A La Carte")
     );
     ```

---

#### UI Rendering

1. **Loading and Error States**:
   - Displays a spinner when loading:
     ```tsx
     if (status === "loading") {
       return <Spinner size="lg" color="red.500" />;
     }
     ```
   - Displays an error message if the fetch fails:
     ```tsx
     if (status === "failed") {
       return <Text color="red.500">Error: {error}</Text>;
     }
     ```

2. **Category Sections**:
   - The menu is divided into sections (`Entrees`, `Sides`, `Drinks`, `Appetizers`).
   - Each section is conditionally rendered if items are present:
     ```tsx
     {filteredEntrees.length > 0 && (
       <Box borderWidth="1px" borderRadius="md" p={3} borderColor="red.300">
         <Heading as="h3" size="sm" mb={2} color="red.600">
           Entrees
         </Heading>
         <Grid templateColumns="repeat(4, 1fr)" gap={2}>
           {filteredEntrees.map((item) => (
             <MenuItem
               key={item.id}
               name={item.name}
               itemType={item.item_type}
               onAddToOrder={() => onAddToOrder(item)}
             />
           ))}
         </Grid>
       </Box>
     )}
     ```

3. **Interactivity**:
   - The `onAddToOrder` callback is triggered when an item is added.

---

#### Chakra UI Usage

- **`Box`**: Used to contain sections with styling and borders.
- **`Grid`**: Displays items in a responsive grid layout.
- **`Heading`**: Titles for menu sections.
- **`Spinner`**: Loading indicator.
- **`Text`**: Error messages and item names.

---

#### Example Usage

```tsx
import React from "react";
import Menu from "./Menu";

const App = () => {
  const handleAddToOrder = (item) => {
    console.log("Item added to order:", item);
  };

  return <Menu type="Plate" onAddToOrder={handleAddToOrder} />;
};

export default App;
```

---

#### Notes

- The component supports different menu configurations by passing different `type` props (e.g., `"Bowl"`, `"Drink"`).
- Redux integration ensures centralized state management and efficient updates.
- Filtering logic allows for flexible and customizable menu layouts.
### Directory is client/app/Cashier/components
---
## Documentation for `CurrentItemDisplay` Component

#### Overview

The `CurrentItemDisplay` component is a React functional component built with TypeScript and Chakra UI. It dynamically displays details of a food item, including its type, price, and associated selections (entrees, sides, drink, appetizer). It validates these selections against predefined requirements for each type of item.

---

#### Props

##### `CurrentItemDisplayProps`

The component accepts a single prop object of type `CurrentItemDisplayProps`:

```typescript
interface CurrentItemDisplayProps {
  currentItem: {
    type: string;         // The type of the current item (e.g., "Bowl", "Plate", etc.)
    price: number;        // The price of the current item
    entrees: {            // An array of selected entrees
      name: string;       // The name of the entree
      quantity: number;   // The quantity of this entree
    }[];
    sides: string[];      // An array of selected side dishes
    drink: string;        // The selected drink (if any)
    appetizer: string;    // The selected appetizer (if any)
  };
}
```

---

#### Constants

##### `ITEM_REQUIREMENTS`

An object that defines the required numbers of entrees, sides, drinks, and appetizers for each type of item:

```typescript
export const ITEM_REQUIREMENTS = {
  "Bowl": { entrees: 1, sides: 2 },
  "Plate": { entrees: 2, sides: 2 },
  "Bigger Plate": { entrees: 3, sides: 2 },
  "A La Carte": { entrees: 1, sides: 0 },
  "Drink": { entrees: 0, sides: 0, drinks: 1 },
  "Appetizer": { entrees: 0, sides: 0, appetizers: 1 },
};
```

If a type is not found in this object, the component provides a default requirement of `{ entrees: 0, sides: 0, drinks: 0, appetizers: 0 }`.

---

#### Functionality

1. **Extract Requirements**:
   The `requirements` for the current item type are fetched from `ITEM_REQUIREMENTS`. If no matching type is found, default requirements are applied.

   ```typescript
   const requirements = ITEM_REQUIREMENTS[currentItem.type] || { entrees: 0, sides: 0, drinks: 0, appetizers: 0 };
   ```

2. **Calculate Selections**:

   - **Entrees**: The total quantity of selected entrees is calculated.
   - **Sides**: The length of the `sides` array represents the number of selected sides.
   - **Drink**: A drink is considered selected if `currentItem.drink` is non-empty.
   - **Appetizer**: An appetizer is considered selected if `currentItem.appetizer` is non-empty.

   ```typescript
   const entreesSelected = currentItem.entrees.reduce((sum, entree) => sum + entree.quantity, 0);
   const sidesSelected = currentItem.sides.length;
   const drinkSelected = currentItem.drink ? 1 : 0;
   const appetizerSelected = currentItem.appetizer ? 1 : 0;
   ```

3. **Render Output**:
   The component renders a vertical stack (`VStack`) with:

   - Item type and price.
   - A divider.
   - Selected entrees, sides, drink, and appetizer, including counts compared to requirements.

   Example rendering logic for entrees:

   ```typescript
   {requirements.entrees > 0 && (
     <>
       <Text color="red.500">
         Selected Entrees: {entreesSelected} / {requirements.entrees}
       </Text>
       {currentItem.entrees.map((entree, index) => (
         <Text key={index} color="red.600">
           - {entree.name} x{entree.quantity}
         </Text>
       ))}
     </>
   )}
   ```

---

#### Chakra UI Usage

- **`VStack`**: A vertical stack for organizing elements with spacing and alignment.
- **`Text`**: For displaying textual content with customizable color, size, and alignment.
- **`Divider`**: A horizontal line used to separate sections.
- **`Box`**: A container for additional spacing and padding.

---

#### Example Usage

```tsx
import React from "react";
import CurrentItemDisplay from "./CurrentItemDisplay";

const sampleItem = {
  type: "Plate",
  price: 10.99,
  entrees: [
    { name: "Orange Chicken", quantity: 1 },
    { name: "Kung Pao Chicken", quantity: 1 },
  ],
  sides: ["Fried Rice", "Chow Mein"],
  drink: "Coke",
  appetizer: "Egg Roll",
};

const App = () => {
  return <CurrentItemDisplay currentItem={sampleItem} />;
};

export default App;
```

---

#### Notes

- The `ITEM_REQUIREMENTS` can be extended or modified to include additional item types.
- Default values for missing types ensure the component remains robust against unexpected inputs.
- Chakra UI styling provides a clean and consistent appearance.

can you also add comments to the code 


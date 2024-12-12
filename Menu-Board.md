# Component: `MenuBoard`
`client/app/MenuBoard/page.tsx`

## Purpose
Dynamically display all menu items, combo options, and prices using `axios` using API requests handled through `axios` and our deployed backend API.

## Logic
  * Fetches menu items using `/items/get-all-items` API endpoint.
  * Fetches menu combo options/prices using `/menu-item-prices/get-menu-items` API endpoint.
  * Updates page with most current menu items and combos.

## State Variables
  * `entrees`: List of entrees fetched from the backend
  * `sides`: List of sides fetched from the backend
  * `appetizers`: List of appetizers fetched from the backend
  * `combos`: List of combos fetched from the backend

## Function: `useEffect`
  * **Purpose:** Fetch menu item data and combo data from the backend on component load
  * **Logic:**
    1. Send `GET` request to `/items/get-all-items`
    2. Format response data to MenuItem datatype
    3. Update `entrees`, `sides`, and `appetizers` states using a switch case based on item type.
    4. Send `GET` request to `/menu-item-prices/get-menu-items`
    5. Format response data to ComboOption datatype
    6. Update `combos` state with response data

## Datatypes
### `MenuItem`
Used to store entree, side, and appetizer data from API request.
```typescript
type MenuItem = {
  name: string;       // Name of item (Orange Chicken, Fried Rice, etc)
  calories?: string;  // Calories of the item
  protein?: string;   // Protein in the item (grams)
  type?: string;      // Type of item (entree, side, appetizer)
  image?: string;     // Image path of the item, this is created from item name
  allergens: string;  // Allergens in the item
};
```

### `ComboOption`
Used to store menu options from API request
```typescript
type ComboOption = {
  name: string;     // Name of menu option (Bowl, Plate, etc)
  price: number;    // Price
  details: string;  // Description of the option (how many sides or entrees are included)
};
```
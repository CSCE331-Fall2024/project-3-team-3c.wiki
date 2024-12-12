### Component: `MenuBoard` - `client/app/MenuBoard/page.tsx`
* **Purpose:** Display all menu items, combo options, and prices.
* **Logic:**
  * Fetches menu items using `/items/get-all-items` API endpoint.
  * Fetches menu combo options/prices using `/menu-item-prices/get-menu-items` API endpoint.
  * Updates page with most current menu items and combos.
* **State Variables:**
  * `entrees`: List of entrees fetched from the backend
  * `sides`: List of sides fetched from the backend
  * `appetizers`: List of appetizers fetched from the backend
  * `combos`: List of combos fetched from the backend

* **Function: `useEffect`**
  * **Purpose:** Fetch menu item data and combo data from the backend on component load
  * **Logic:**
    1. Send `GET` request to `/items/get-all-items`
    2. Format response data to MenuItem datatype
    3. Update `entrees`, `sides`, and `appetizers` states using a switch case based on item type.
    4. Send `GET` request to `/menu-item-prices/get-menu-items`
    5. Format response data to ComboOption datatype
    6. Update `combos` state with response data
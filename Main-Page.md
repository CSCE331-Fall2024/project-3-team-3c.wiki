# Component: `HomePage`
`client/app/page.tsx`

## Purpose
Display the landing page with dynamic weather based on current location.

## Logic
* Load buttons to access other pages of the POS system (customer view, manager view, menu board, employee view)
* Fetch location and weather information based on user location

## State Variables
* `location`: Contains latitude and longitude coordinates for the user's current location
* `weather`: Stores weather data fetched from OpenWeather API

## Constant Variables
* `openWeather`: Create `OpenWeatherMap` object using our API key. This is from the `openweathermap-ts` [npm package](https://www.npmjs.com/package/openweathermap-ts).

## Function `getUserLocation()`
* **Purpose:** Fetch user location from browser using `navigator.geolocation.getCurrentPosition()`
* **Logic:**
  1. If browser has a geolocation object, call its `getCurrentPosition` function and return current latitude and longitude
  2. Update `location` state to new latitude and longitude
  3. If error, then browser does not support geolocation
* **Returns:** None

## Function `useEffect`
* **Purpose:** Call `getUserLocation()` and then fetch weather data from OpenWeather API
* **Logic:**
  1. First `useEffect` hook calls `getUserLocation()` to update current location
  2. Wait until `location` state is updated, then call second `useEffect` hook
  3. Call `openWeather.getCurrentWeatherByGeoCoordinates`
  4. Update `weather` state with response data
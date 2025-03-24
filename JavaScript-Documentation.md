# JavaScript Documentation

This page provides an overview of the key JavaScript files and functions used in the Weather App, detailing their purpose and functionality.

---

## 1. main.js
This file handles the global functionality of the app, including theme toggling and hamburger menu implementation.

### Key Functions
```js
setTheme(theme)
```
* **Purpose:** Sets the theme of the app (light or dark).
* **Description:**
    * Updates the `data-theme` attribute on the root element.
    * Ensures the toggle switch reflects the current theme.

```js
prefersDarkScheme()
```
* **Purpose:** Detects the user's system preference for dark mode.
* **Description:**
    * Automatically sets the initial theme based on user's system settings.
* **Relevant commit:** [Switch is checked if user has dark mode enabled on load](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/ee5a11ec71c2bc70bcbfdd720d6f18ff835647ce)

#### Hamburger Menu Event Listener
* **Purpose:** Toggles the visibility of the hamburger menu
* **Description:**
    * Displays the navigation menu when the hamburger icon is clicked.
* **Relevant commits:** [Fixed hamburger JS + some CSS](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/1d2579b1ee6465e10c8a2d63e29d4fdeb06ac844)

---

## 2. tile-map.js
This file manages the interactive map functionality using Leaflet.js.

### Key Functions
```js
initializeMap(mapId)
```
* **Purpose:** Initializes the map and adds weather layers.
* **Description:**
    * Centers the map on user's geolocation
    * Allows users to toggle between different weather layers (e.g., temperature, clouds).
    * Adds city markers with temperature and capital names.

```js
addCityMarkers(map)
```
* **Purpose:** Adds markers for cities on the map.
* **Description:**
   * Fetches weather data for capitals and displays temperature and names as markers.
   * Uses custom icons for markers.
* **Relevant commits:** [Added layering to maps](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/4f15647beed5c237eed1b3aa5bcba71fdc895331#diff-b1bcf0fa8c7cb298699a6405339c97051fc57c2ba44e315ec02d50468a5f198b)

```js
fetchAllCountries()
```
* **Purpose:** Fetches a list of all countries and their capitals.
* **Description:**
    * Uses the GeoNames API to retrieve country and capital data.

---

## 3. api-fetches.js
This file contains functions for fetching data from external APIs.

### Key Functions
```js
fetchPollenData(cityName)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
weatherFetchForecast(city)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
weatherFetchCurrent(city)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
getCityName(lat, lon)
```
* **Purpose:** fetches city name based on coordinates
* **Description:**
   * Uses the OpenWeatherMap Geocoding API to reverse geocode coordinates.

```js
airQualityFetch(lat, lon)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

---

## 4. home-page.js
This file handles the weather functionality on the home page.

### Key Functions
```js
initializeWeather()
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
displayWeatherData(cityName)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

---

## 5. air-quality.js
This file manages the air quality and pollen data functionality.

### Key Functions

```js
initializeData()
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
displayPollenInfo(cityName)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**

```js
displayAirQuality(lat, lon, cityTitle, wind)
```
* **Purpose:**
* **Description:**
   *
* **Relevant commits:**
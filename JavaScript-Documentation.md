# JavaScript Documentation

This page provides an overview of the key JavaScript files and functions used in the Weather App, detailing their purpose and functionality.

---

## 1. main.js
This file handles the global functionality of the app, including theme toggling and hamburger menu implementation.

### Key Functions
`setTheme(theme)`
* **Purpose:** Sets the theme of the app (light or dark).
* **Description:**
    * Updates the `data-theme` attribute on the root element.
    * Ensures the toggle switch reflects the current theme.

`prefersDarkScheme()`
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
`initializeMap(mapId)`
* **Purpose:** Initializes the map and adds weather layers.
* **Description:**
    * Centers the map on user's geolocation
    * Allows users to toggle between different weather layers (e.g., temperature, clouds).
    * Adds city markers with temperature and capital names.

`addCityMarkers(map)`
* **Purpose:** Adds markers for cities on the map.
* **Description:**
   * Fetches weather data for capitals and displays temperature and names as markers.
   * Uses custom icons for markers.
* **Relevant commits:** [Added layering to maps](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/4f15647beed5c237eed1b3aa5bcba71fdc895331#diff-b1bcf0fa8c7cb298699a6405339c97051fc57c2ba44e315ec02d50468a5f198b)

`fetchAllCountries()`
* **Purpose:** Fetches a list of all countries and their capitals.
* **Description:**
    * Uses the GeoNames API to retrieve country and capital data.

---

## 3. api-fetches.js
This file contains functions for fetching data from external APIs.

### Key Functions
`fetchPollenData(cityName)`
* **Purpose:** Makes a fetch request to recieve pollen data. 
* **Description:** The function utilizes a URL where a city name can be passed to get the data for that specific city. The parameter 'cityName' takes the city name from somewhere in the code, it could be a formData object, a value or whatever. As long as it's a string and a valid city. The function uses that string to fetch the data for that specific name.
   *
* **Relevant commits:**

`weatherFetchForecast(city)`
* **Purpose:** The function fetches weather data over a longer period of time.
* **Description:** The function is used in places where weatherdata is displayed for a longer period of time than just the same day.
   *
* **Relevant commits:**

`weatherFetchCurrent(city)`
* **Purpose:** The function fetches weather data for a specific city. 
* **Description:** This function also uses a parameter (city) to take a city name in string format to pass in the URL to get the data for that specific city. The function can be used to display weather data but is also used to recieve coordinates for cities to be passed in other fetch-functions whom expect latitude and longitude instead of a cityname. 
   *
* **Relevant commits:**

`getCityName(lat, lon)`
* **Purpose:** Fetches city name based on coordinates.
* **Description:**
   * Uses the OpenWeatherMap Geocoding API to reverse geocode coordinates. Used for converting coordinates into citynames. Like the function above but in reverse. 

`airQualityFetch(lat, lon)`
* **Purpose:** This function fetches air quality data.
* **Description:** This function utilizes latitude and longitude to fetch air quality and pollen data for specific locations. This is where the weatherFetchCurrent function can be used for other things than solely fetching weather data. The coordinates provided by that function when entering a cityname can be passed in this function to recieve AQ-data for the same location. Essentially a chain of API fetch calls.
   *
* **Relevant commits:**

---

## 4. home-page.js
This file handles the weather functionality on the home page.

### Key Functions
`initializeWeather()`
* **Purpose:** This function initializes the displayFunction.
* **Description:** This function gets the geoLocation of the user and displays the weather data automatically for the location of the user.
   *
* **Relevant commits:**

`displayWeatherData(cityName)`
* **Purpose:** Displays weather data.
* **Description:** This function displays weather data for a specific city. Like many other functions in this project, the parameter takes the city name as a string and passes it in the fetch URL, getting the data for that specific location. It's used on the landing page and is used in other initialization functions to display the data. 

function **intitializeWeather()** {
  navigator.geolocation.getCurrentPosition(async (position) => {
    const { latitude, longitude } = position.coords;
    const cityName = **await getCityName(latitude, longitude)**;
    console.log(cityName[0].name);
    const currentData = **await weatherFetchCurrent(cityName[0].name)**; <============== In this function there are multiple functions that are ran 
                                                                                         before the final displaying function is ran. 
    console.log(currentData);
    const forecast = **await weatherFetchForecast(cityName[0].name)**;
    const cityNameIn = forecast.city.name;
    **await displayWeatherData(cityNameIn)**;
    return cityName;
  });
}


   *
* **Relevant commits:**

---

## 5. air-quality.js
This file manages the air quality and pollen data functionality.

### Key Functions

`initializeData()`

* **Purpose:** Auto init and checking conditions.
* **Description:** The purpose of this function is to refactor the display functionality. Instead of writing all functionality that checks for DOM-inputs  in both displayPollenInfo and displayAirQuality functions, the functionality is isolated in one function that based on factors such as input values decides which of the displaying functions that should run. The function listens on form and input elements and based on that data runs the correct display function. It also gets the current location of the user and displays pollen or AQ data for that location automatically.
   *
* **Relevant commits:**

`displayPollenInfo(cityName)`

* **Purpose:** Displays pollen info
* **Description:** This function uses the argument passed (city name) to fetch the pollen information of that specific location and displays it to the DOM.
   *
* **Relevant commits:**

`displayAirQuality(lat, lon, cityTitle, wind)`
* **Purpose:** Displays AQ data
* **Description:** This function takes coordinates and displays the current AQ data for that location. The lat and lon is converted using the convering function getCityName(). The citytTitle parameter is used for displaying the city name in the DOM. Having it as a parameter ensures that whatever city can be passed in the function and  displayed since the function itself does not provide the cityname. The wind parameter is the same. It's used for displaying windspeed but is provided as an argument in another function since this function only acts like a shell and the important information comes from other functions. 
   *
* **Relevant commits:**
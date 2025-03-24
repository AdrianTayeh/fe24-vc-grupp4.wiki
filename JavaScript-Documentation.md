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

`prefersDarkScheme`
* **Purpose:** Detects the user's system preference for dark mode.
* **Description:**
    * Automatically sets the initial theme based on user's system settings.
* **Relevant commit:** [Switch is checked if user has dark mode enabled on load](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/ee5a11ec71c2bc70bcbfdd720d6f18ff835647ce)

#### Hamburger Menu Event Listener
* **Purpose:** Toggles the visibility of the hamburger menu
* **Description:**
    * Displays the navigation menu when the hamburger icon is clicked.
* **Relevant commits:** [Fixed hamburger JS + some CSS](https://github.com/AdrianTayeh/fe24-vc-grupp4/commit/1d2579b1ee6465e10c8a2d63e29d4fdeb06ac844)
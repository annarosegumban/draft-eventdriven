# Sunset Locator: Point-to-Point Gas Consumption Calculator
 - Sunset Locator is a web-based application that helps users plan a journey while exploring sunset destinations. Users can enter their starting location and destination, select a vehicle, and view travel information such as route distance, sunrise and sunset times, daylight duration, sunset score, and estimated fuel expenses.
 - The application provides an interactive map and a simple interface to make travel planning easier and more convenient.

## Project Objectives

- Help users plan routes between two locations.
- Display sunrise and sunset information.
- Calculate estimated fuel consumption and travel expenses.
- Display the travel route using an interactive map.
- Provide a user-friendly and responsive website.

## Limitations

- The sunset score is based on the cloud-cover percentage selected by the user.
- Fuel expenses depend on the estimated vehicle fuel efficiency and gasoline price.
- Actual travel distance and conditions may differ from the displayed route.
- The website requires an internet connection because its map, location search, route calculation, and sunset information depend on external online services.
- Actual fuel consumption may vary depending on traffic, road conditions, vehicle condition, speed, and driving habits.

## Technologies Used

- **HTML** – Creates the structure and content of the website.
- **CSS3** – Handles the website's design, colors, layout, and responsive appearance.
- **JavaScript** – Provides the website's functionality and interactive features.
- **Leaflet.js** – Displays the interactive map.
- **OpenStreetMap** – Provides map data and map tiles.

## Fuel Cost Calculation

The application estimates fuel consumption and travel expenses using the following formulas:

**Fuel Consumption:**

Fuel Used = Distance ÷ Vehicle Fuel Efficiency


**Estimated Fuel Cost:**

Fuel Cost = Fuel Used × Gasoline Price

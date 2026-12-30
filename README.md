Weather Forecast App
A React web app for checking current weather conditions and upcoming forecasts for a selected city. The project demonstrates API integration, React state management, and dynamic UI updates.
Features
- Search for a city by name.
- Convert city names into coordinates through the Open-Meteo Geocoding API.
- Fetch weather data from the Open-Meteo Forecast API.
- Display current-weather information and additional weather details.
- Show a six-day forecast with minimum and maximum temperatures, weather descriptions, and icons.
- Update the displayed forecast when another city is selected.
Tech Stack
- React
- JavaScript (JSX)
- CSS
- Vite
- Open-Meteo APIs
Run Locally
Requirements: Node.js and npm. An internet connection is needed to retrieve weather data.
git clone https://github.com/ThodorisStinis/forecast-weather.git
cd forecast-weather
npm install
npm run dev
Open the local URL shown in the terminal (usually http://localhost:5173).
Data Source
Weather and location information come from Open-Meteo. Forecasts depend on the availability and accuracy of the external service.
Project Scope
This is a front-end learning and portfolio project. It is not a commercial forecasting service.
Author
Theodoros Stinis — GitHub

# Weather App - Client

React (Vite) frontend for the MERN weather app. It needs the weather-server running.

## Features

- Search by city or current location
- Current weather, 24-hour and 5-day forecast
- Celsius / Fahrenheit toggle
- Favorite cities and recent searches

## Structure

    weather-client/
    ├── src/
    │   ├── components/
    │   │   ├── SearchBar.jsx
    │   │   ├── WeatherCard.jsx
    │   │   ├── Forecast.jsx
    │   │   └── CityList.jsx
    │   ├── App.jsx
    │   ├── api.js
    │   ├── index.css
    │   └── main.jsx
    ├── .env.example
    ├── index.html
    ├── package.json
    └── vite.config.js

## Setup

    npm install
    cp .env.example .env

On Windows, use `copy .env.example .env`.

`.env`:

    VITE_API_URL=http://localhost:5000/api

Run:

    npm run dev

Open http://localhost:5173

Build for production:

    npm run build

When deploying, set `VITE_API_URL` to the public URL of your server, for example `https://your-server.onrender.com/api`.

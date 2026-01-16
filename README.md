# Act4 - Weather Application

A full-stack Weather application that fetches and displays weather data, built with NestJS backend and React frontend.

## 🚀 Tech Stack

### Backend
- **NestJS** - Progressive Node.js framework
- **TypeScript** - Type-safe JavaScript
- **Weather API Integration** - External weather data provider
- **Database Service** - Local data storage and caching

### Frontend
- **React** - UI library
- **Vite** - Fast build tool
- **CSS** - Custom styling
- **Weather Icons** - Visual weather representations

## 📁 Project Structure

```
Act4-Weather/
├── weather-backend/          # NestJS REST API
│   ├── src/
│   │   ├── weather/          # Weather module
│   │   │   ├── weather.service.ts
│   │   │   ├── weather.controller.ts
│   │   │   └── database.service.ts
│   │   └── main.ts           # Entry point
│   └── package.json
└── weather-frontend/         # React application
    ├── src/
    │   ├── App.jsx           # Main component
    │   ├── Weather.jsx       # Weather display component
    │   └── assets/weathers/  # Weather icons/images
    └── package.json
```

## 🎯 Features

### Weather Information
- ✅ Fetch current weather data
- ✅ Search weather by city name
- ✅ Display temperature, humidity, wind speed
- ✅ Weather condition icons
- ✅ Local data caching
- ✅ Weather history storage

### UI Features
- ✅ Real-time weather updates
- ✅ Responsive design
- ✅ Visual weather icons
- ✅ City search functionality

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Weather API Key (e.g., OpenWeatherMap, WeatherAPI)

### Backend Setup

1. Navigate to backend directory:
   ```bash
   cd weather-backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   - Create a `.env` file in the weather-backend directory
   - Add the following variables:
     ```
     PORT=3000
     WEATHER_API_KEY=your_weather_api_key
     WEATHER_API_URL=https://api.openweathermap.org/data/2.5
     DATABASE_PATH=./weather.db
     ```

4. Start the development server:
   ```bash
   npm run start:dev
   ```

The backend will run on `http://localhost:3000` (default)

### Frontend Setup

1. Navigate to frontend directory:
   ```bash
   cd weather-frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables (if needed):
   - Create a `.env` file in the weather-frontend directory
   - Add your API base URL:
     ```
     VITE_API_URL=http://localhost:3000
     ```

4. Start the development server:
   ```bash
   npm run dev
   ```

The frontend will run on `http://localhost:5173` (default for Vite)

## 📝 API Endpoints

### Weather
- `GET /weather` - Get current weather for default location
- `GET /weather/:city` - Get weather for specific city
- `GET /weather/coordinates/:lat/:lon` - Get weather by coordinates
- `GET /weather/history` - Get weather history
- `POST /weather/save` - Save weather data to local database

## 🌤️ Weather Data Structure

A typical weather response includes:
- `location` - City name and country
- `temperature` - Current temperature (°C or °F)
- `feels_like` - Perceived temperature
- `condition` - Weather condition (Clear, Cloudy, Rainy, etc.)
- `humidity` - Humidity percentage
- `wind_speed` - Wind speed (m/s or mph)
- `pressure` - Atmospheric pressure
- `icon` - Weather icon code
- `timestamp` - Data timestamp

## 🔑 Getting Weather API Key

### OpenWeatherMap (Recommended)
1. Visit [https://openweathermap.org/api](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to API Keys section
4. Copy your API key
5. Add to `.env` file as `WEATHER_API_KEY`

### Alternative Providers
- **WeatherAPI**: [https://www.weatherapi.com](https://www.weatherapi.com)
- **AccuWeather**: [https://developer.accuweather.com](https://developer.accuweather.com)

## 🧪 Testing

### Backend Tests
```bash
cd weather-backend
npm run test
```

### End-to-End Tests
```bash
cd weather-backend
npm run test:e2e
```

## 📚 Documentation

- Backend API documentation: [weather-backend/BACKEND_DOCUMENTATION.md](weather-backend/BACKEND_DOCUMENTATION.md)
- Backend README: [weather-backend/README.md](weather-backend/README.md)
- Frontend README: [weather-frontend/README.md](weather-frontend/README.md)

## 👨‍💻 Development

### Backend Architecture
The backend uses NestJS with the following structure:
- **Weather Service** - Fetches data from external weather API
- **Database Service** - Handles local data storage and caching
- **Weather Controller** - HTTP request handlers
- **Caching Strategy** - Reduces API calls and improves performance

### Frontend Development
The frontend is built with React and features:
- **Weather Component** - Main weather display with icons
- **Search Functionality** - City-based weather lookup
- **Responsive Design** - Mobile-friendly interface
- **Asset Management** - Custom weather icons

## 🎨 Weather Icons

The application includes custom weather icons for:
- ☀️ Clear/Sunny
- ☁️ Cloudy/Overcast
- 🌧️ Rainy
- ⛈️ Thunderstorm
- 🌨️ Snowy
- 🌫️ Foggy/Misty

Icons are located in `weather-frontend/src/assets/weathers/`

## 🚢 Deployment

### Backend Deployment
- Set environment variables in production
- Ensure Weather API key is configured
- Set up database persistence

### Frontend Deployment
- Build the production bundle: `npm run build`
- Deploy the `dist` folder to hosting service
- Configure API URL for production backend

## 📄 License

This project is part of Laboratory Activities coursework.

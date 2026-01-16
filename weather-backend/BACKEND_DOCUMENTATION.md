# Act4-Weather - Backend Documentation

## Overview
A weather API that fetches current weather and forecasts from OpenWeatherMap API. Tracks search history in a MySQL database. No authentication required - public API.

## Architecture

### Technology Stack
- **Framework**: NestJS
- **Database**: MySQL with mysql2 (raw connection, not TypeORM)
- **External API**: OpenWeatherMap API
- **Language**: TypeScript

### Project Structure
```
weather-backend/src/
├── main.ts                 # Application entry point
├── app.module.ts          # Root module configuration
└── weather/                # Weather feature module
    ├── weather.module.ts
    ├── weather.controller.ts
    ├── weather.service.ts
    └── database.service.ts  # Raw MySQL connection service
```

## File-by-File Breakdown

### 1. `main.ts`
**Purpose**: Application bootstrap and server configuration

**Process**:
1. Creates NestJS application instance
2. Enables CORS for multiple frontend origins:
   - `http://localhost:5173`
   - `http://localhost:5174`
3. Allows GET and POST methods
4. Starts HTTP server on port 3000

### 2. `app.module.ts`
**Purpose**: Root application module - configures dependencies

**Process**:
1. Imports `ConfigModule` globally for environment variables
2. Imports `WeatherModule` for weather functionality
3. Note: No TypeORM - uses raw MySQL connection

### 3. `weather.module.ts`
**Purpose**: Weather module configuration

**Process**:
1. Registers `WeatherService` and `DatabaseService` as providers
2. Registers `WeatherController` for HTTP endpoints
3. Both services are available within the module

### 4. `database.service.ts`
**Purpose**: Manages raw MySQL database connection and operations

**Process**:
1. Implements `OnModuleInit` to initialize connection on startup
2. Uses `mysql2/promise` for async MySQL operations
3. Reads database config from `ConfigService`

**Methods**:

#### `onModuleInit()`
- **Process**:
  1. Creates MySQL connection using environment variables:
     - `DATABASE_HOST`
     - `DATABASE_USER`
     - `DATABASE_PASSWORD`
     - `DATABASE_NAME`
  2. Creates `search_history` table if it doesn't exist
  3. Table structure:
     - `id`: Auto-increment primary key
     - `city`: City name (VARCHAR 255)
     - `searched_at`: Timestamp (auto-set)

#### `addSearch(city)`
- **Process**:
  1. Inserts city name into `search_history` table
  2. Timestamp automatically set by database
- **Returns**: Promise that resolves when saved

#### `getRecentSearches(limit)`
- **Process**:
  1. Queries `search_history` table
  2. Orders by `searched_at` descending (newest first)
  3. Limits results (default: 5)
- **Returns**: Array of recent searches

### 5. `weather.service.ts`
**Purpose**: Weather data business logic and API integration

**Methods**:

#### `getWeather(city)`
- **Process**:
  1. Validates city parameter (returns error if empty)
  2. Gets `OPENWEATHER_API_KEY` from `ConfigService`
  3. Encodes city name for URL
  4. **Fetches Current Weather**:
     - Calls OpenWeatherMap current weather API
     - URL: `https://api.openweathermap.org/data/2.5/weather`
     - Parameters: `q` (city), `appid` (API key), `units=metric`
     - Returns error if city not found
  5. **Saves Search to Database**:
     - Calls `databaseService.addSearch(city)`
  6. **Fetches 5-Day Forecast**:
     - Calls OpenWeatherMap forecast API
     - URL: `https://api.openweathermap.org/data/2.5/forecast`
     - Same parameters as current weather
  7. **Processes Forecast Data**:
     - Extracts one forecast per day (5 days total)
     - Groups by date (removes duplicates)
     - Limits to 5 days
  8. **Replaces Today's Forecast**:
     - Replaces first forecast entry with current live data
  9. **Returns Structured Response**:
     - City name
     - Current conditions (temperature, description, feels_like, humidity, wind_speed)
     - 5-day forecast array

**Returns**: 
```json
{
  "city": "London",
  "current": {
    "temperature": 15.5,
    "description": "clear sky",
    "feels_like": 14.2,
    "humidity": 65,
    "wind_speed": 3.2
  },
  "forecast": [
    {
      "date": "2024-01-15",
      "temp": 15.5,
      "description": "clear sky"
    },
    // ... 4 more days
  ]
}
```

#### `getSearchHistory()`
- **Process**:
  1. Delegates to `databaseService.getRecentSearches()`
- **Returns**: Array of recent weather searches

### 6. `weather.controller.ts`
**Purpose**: HTTP endpoints for weather data

**Endpoints**:

#### `GET /weather?city=<city_name>`
- **Process**:
  1. Extracts `city` from query parameter
  2. Calls `weatherService.getWeather(city)`
  3. Returns weather data or error
- **Example**: `GET /weather?city=London`

#### `GET /weather/history`
- **Process**:
  1. Calls `weatherService.getSearchHistory()`
  2. Returns array of recent searches
- **Returns**: Recent search history

## Data Flow

### Getting Weather Data
```
Client Request (GET /weather?city=London)
    ↓
WeatherController.getWeather()
    ↓
WeatherService.getWeather()
    ↓
Fetch from OpenWeatherMap API (Current Weather)
    ↓
DatabaseService.addSearch() → Save to database
    ↓
Fetch from OpenWeatherMap API (5-Day Forecast)
    ↓
Process and group forecast data
    ↓
Replace today with current data
    ↓
Response (Structured weather data)
```

### Getting Search History
```
Client Request (GET /weather/history)
    ↓
WeatherController.getHistory()
    ↓
WeatherService.getSearchHistory()
    ↓
DatabaseService.getRecentSearches()
    ↓
Query MySQL database
    ↓
Response (Array of searches)
```

## Database Schema

### search_history Table
```sql
CREATE TABLE IF NOT EXISTS search_history (
    id INT AUTO_INCREMENT PRIMARY KEY,
    city VARCHAR(255) NOT NULL,
    searched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Environment Variables

Required in `.env` file:
```env
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=root
DATABASE_PASSWORD=
DATABASE_NAME=weather_db
OPENWEATHER_API_KEY=your_openweather_api_key_here
```

## External API Integration

### OpenWeatherMap API

**Current Weather Endpoint**:
```
GET https://api.openweathermap.org/data/2.5/weather
?q={city}
&appid={API_KEY}
&units=metric
```

**5-Day Forecast Endpoint**:
```
GET https://api.openweathermap.org/data/2.5/forecast
?q={city}
&appid={API_KEY}
&units=metric
```

**Response Codes**:
- `200`: Success
- `404`: City not found
- `401`: Invalid API key

## Key Features

1. **Dual API Calls**: Fetches both current weather and forecast
2. **Search History**: Tracks all city searches
3. **Data Processing**: Groups forecast data by day
4. **Error Handling**: Returns user-friendly error messages
5. **No Authentication**: Public API (no user accounts)

## Error Handling

- **City Required**: Returns error if city parameter is missing
- **City Not Found**: Returns error from OpenWeatherMap API
- **API Key Issues**: Returns error if API key is invalid/missing
- **Database Errors**: Handled by try-catch in service methods

## Important Notes

1. **API Key Required**: Must have valid OpenWeatherMap API key
2. **Raw MySQL**: Uses mysql2 directly, not TypeORM
3. **No User Authentication**: All searches are public
4. **Rate Limiting**: OpenWeatherMap has rate limits (check their docs)
5. **Units**: All temperatures in Celsius (metric)

## Testing Recommendations

1. Test with valid cities (London, New York, Tokyo)
2. Test with invalid cities (should return error)
3. Test with empty city parameter
4. Test search history endpoint
5. Test with missing API key (should fail gracefully)
6. Verify database saves searches correctly
7. Test forecast data structure

## Getting OpenWeatherMap API Key

1. Go to [openweathermap.org](https://openweathermap.org/)
2. Sign up for free account
3. Navigate to API keys section
4. Generate new API key
5. Add to `.env` file as `OPENWEATHER_API_KEY`



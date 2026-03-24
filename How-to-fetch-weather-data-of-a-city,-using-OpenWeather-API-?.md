## Introduction

The OpenWeather API is a set of web-based services that provides real time and historical weather data for locations around the world. Developers use them to integrate weather information into websites, mobile apps, and other software.   

### Key features of OpenWeather Api include:
- Providing current weather data: Temperature, humidity, wind speed, etc.
- Providing weather forecasts: Hourly and daily weather predictions.
- Providing historical data: Past weather records for analysis.
- Providing geolocation support: Search by city name, coordinates, or ZIP code.
- Providing responses in multiple formats: JSON, XML, and others.
### How it works:

A client application:
- Sends an HTTP request (usually with an API key) to OpenWeather’s servers.
- The OpenWeather's server receives and processes the incoming request.
- It fetches the requested weather data  and returns it in a structured format (commonly JSON).

## How the fetch Weather API works ?
This API is used to fetch real time weather data of a location.

## Endpoint
```http
GET /weather
```

## Base URL
```http
https://api.weather.com/v1
```
## Full Request URL
```http
https://api.weather.com/v1/weather?city=Bangalore&units=metric
```

## Request Parameters
| Parameter | Type | Description |
| --------- | ---- | ----------- |
| city | string | Name of the city |
| units | string | Unit system (metric or imperial) |
| apiKey | string | API key for authentication |

## Sample Request
```http
GET /weather?city=Bangalore&units=metric&apiKey=your_api_key
```
## Sample Response
```JSON
{
  "city": "Bangalore",
  "temperature": 28,
  "unit": "Celsius",
  "description": "Partly cloudy",
  "humidity": 65,
  "windSpeed": 12
}
```
##  Response Field Description
| Field | Type | Description |
| --- | --- | --- |
| city | string | Name of the city |
| temperature | number | Current temperature |
| unit | string | Temperature unit |
| description | string | Weather condition summary |
| humidity | number | Humidity percentage |
| windSpeed | number | Speed of the wind (km/hr or m/hr)|

## Explanation
In this example, the client application sends a GET request to the /weather endpoint with query parameters such as city and units, along with apiKey for authentication. The API processes the request, retrieves weather data from the server, and returns a structured JSON response. The application then uses this data to display weather information to the user.
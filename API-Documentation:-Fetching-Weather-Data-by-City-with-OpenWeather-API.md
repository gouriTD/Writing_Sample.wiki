## Introduction

The OpenWeather API is a set of web-based services that provide real-time and historical weather data for locations around the world. Developers use them to integrate weather information into websites, mobile apps, and other software.   

### Key Features

- Current weather data including temperature, humidity, and wind speed
- Hourly and daily weather forecasts
- Historical weather records
- Geolocation-based search using city names, coordinates, or ZIP codes
- Responses in multiple formats such as JSON and XML

### How It Works

A client application:

- Sends an HTTP request, usually along with an API key, to the OpenWeather server.
- The OpenWeather server validates the incoming request.
- The server processes the request and retrieves the required weather data.
- The API returns the weather data in a structured format, commonly JSON.

## How the Fetch Weather API Works
This API is used to fetch real-time weather data for a location.

### Authentication

The OpenWeather API requires a valid API key in every request. You can get your API key by signing up on [OpenWeather](https://openweathermap.org/), once registered, it’s available in the *‘My API Keys’* section of your profile.

The API key:

- verifies the identity of the user
- determines which services and data can be accessed
- enforces rate limits and usage quotas

### Endpoint
```http
GET /weather
```

### Base URL
```http
https://api.openweathermap.org/data/2.5
```
### Full Request URL
```http
https://api.openweathermap.org/data/2.5/weather?lat=12.9716&lon=77.5946&appid=your_api_key
```

### Request Parameters
| Parameter | Type | Description | Required |
| --------- | ---- | ----------- | -------- |
| lat | number | Latitude of preferred location | Yes |
| lon | number | Longitude of preferred location | Yes |
| appid | string | API key for authentication | Yes |

### Sample Request
```http
GET https://api.openweathermap.org/data/2.5/weather?lat=12.9716&lon=77.5946&appid=your_api_key
```
### Sample Response
```JSON
{
    "coord": {
        "lon": 77.59,
        "lat": 12.97
    },
    "weather": [
        {
            "id": 800,
            "main": "Clear",
            "description": "clear sky",
            "icon": "01d"
        }
    ],
    "base": "stations",
    "main": {
        "temp": 304.31,
        "feels_like": 303.72,
        "temp_min": 303.1,
        "temp_max": 305.15,
        "pressure": 1010,
        "humidity": 36,
        "sea_level": 1010,
        "grnd_level": 914
    },
    "visibility": 6000,
    "wind": {
        "speed": 6.71,
        "deg": 128,
        "gust": 19.22
    },
    "clouds": {
        "all": 1
    },
    "dt": 1775025557,
    "sys": {
        "type": 2,
        "id": 2017753,
        "country": "IN",
        "sunrise": 1775004357,
        "sunset": 1775048458
    },
    "timezone": 19800,
    "id": 1277333,
    "name": "Bengaluru",
    "cod": 200
}
```
###  Response Field Description
| Field | Type | Description |
| --- | --- | --- |
| coord | object | Geographic coordinates of a location |
| weather | array | Weather condition details|
| base | string | Internal parameter used by the API |
| main | object | Detailed weather information |
| visibility | number | Visibility distance in meters |
| wind | object | Wind speed, direction, and gust information |
| clouds | object | Cloudiness information |
| dt | number | Current timestamp |
| sys | object | Sunrise and sunset information |
| timezone | number | Timezone offset in seconds |
| id | number | Place ID |
| name | string | Name of the place |
| cod | number | Response status code |

### Error Response Format

All error responses follow the structure below:
```JSON
{
    "cod": number,
    "message": string
}
```

### Response Code.

| Status Code | Description |
| ----------- | ----------- |
| 200 | Request successful |
| 400 | Missing or invalid `lat` or `lon` values |
| 401 | Unauthorized (invalid API key) |
| 404 | Requested resource not found |
| 500 | Internal server error |

### Explanation
In this example, the client application sends a GET request to the `/weather` endpoint with query parameters such as latitude and longitude values, along with the `appid` API key parameter for authentication. The API processes the request, retrieves weather data, and returns a structured JSON response. The application then uses this data to display weather information to the user.
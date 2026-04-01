## Introduction

The OpenWeather API is a set of web-based services that provides real time and historical weather data for locations around the world. Developers use them to integrate weather information into websites, mobile apps, and other software.   

### Key features of OpenWeather Api include:
- Provides current weather data: Temperature, humidity, wind speed, etc.
- Provides weather forecasts: Hourly and daily weather predictions.
- Provides historical data: Past weather records for analysis.
- Provides geolocation support: Search by city name, coordinates, or ZIP code.
- Provides responses in multiple formats: JSON, XML, and others.
### How it works:

A client application:
- Sends an HTTP request (usually with an API key) to OpenWeather’s servers.
- The OpenWeather's server receives and processes the incoming request.
- It fetches the requested weather data  and returns it in a structured format (commonly JSON).

## How the fetch Weather API works ?
This API is used to fetch real time weather data of a location.

### Authentication

The OpenWeather API requires a valid API key in every request. You can get your API key by signing up on [OpenWeather](https://openweathermap.org/), once registered, it’s available in the *‘My API Keys’* section of your profile.

The API key ensures:
- you are a verified user.
- determines what services/data you can access.
- enforces rate limit and quotas.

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
| Parameter | Type | Description |
| --------- | ---- | ----------- |
| lat | number | Latitude of preferred location |
| lon | number | Longitude of preferred location |
| apiKey | string | API key for authentication |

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
| coord | object | longitude and latitude values of a place |
| weather | object | weather description of the place|
| base | string | station |
| main | object | detailed weather information |
| visibility | number | visibility of the place in % |
| wind | object | windspeed, gust value, angle in % |
| clouds | string | clouds presence |
| dt | number | current timestamp of the place |
| sys | object | sunset, sunrise information of the place |
| timezone | number | timezone of the place |
| id | number | place id |
| name | string | name of the place |
| cod | number | response status code |


### Response Code.
- **200** - Request successful.

### Error Response Format

All error responses follow the structure below:
```JSON
{
    "cod": number,
    "message": string
}
```

### Error Codes
- **400** - Bad Request (missing or invalid `lat` or `lon` values)
```JSON
{
    "cod": 400,
    "message": "Nothing to geocode"
}
```
- **401** - Unauthorized (invalid API key)
```JSON
{
    "cod": 401,
    "message": "Invalid API key. Please see https://openweathermap.org/faq#error401 for more info."
}
```
- **404** – Not Found
```JSON
{
    "cod": 404,
    "message": "Requested resource not found"
}
```
- **500** – Internal Server Error
```JSON
{
    "cod": 500,
    "message": "An unexpected error occurred on the server"
}
```

### Explanation
In this example, the client application sends a GET request to the /weather endpoint with query parameters such as latitude and longitude values, along with apiKey for authentication. The API processes the request, retrieves weather data from the server, and returns a structured JSON response. The application then uses this data to display weather information to the user.
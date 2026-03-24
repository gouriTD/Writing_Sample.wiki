# Table of content
1. [Introduction](#introduction)
2. [Why are APIs used?](#why-are-apis-used)
3. [Real-world Example](#real-world-example)
4. [How API works?](#how-api-works)
5. [Core components of an API](#core-components-of-an-api)
6. [Types of APIs](#types-of-apis)
7. [API Architectural Styles](#api-architectural-styles)
8. [Simple API Example](#simple-api-example)
9. [Benefits of using API](#benefits-of-using-api)
10. [Conclusion](#conclusion)

## Introduction  
An API (Application Programming Interface) enables communication between different software applications. It acts as an intermediary that defines how systems interact, allowing data to be exchanged efficiently and securely.
## Why are APIs used?  
APIs are designed to simplify and standardize communication between systems. Instead of developing functionality from scratch, developers can use APIs to access existing services.

Key purposes of API include:

- Enabling communication between frontend and backend systems
- Supporting integration with third-party services
- Encouraging reuse of existing functionality
- Reducing development time

## Real-world Example
Consider a weather application on a mobile device:
1. The user opens the weather application.
2. The user selects a city.
3. The application makes a request to the weather server for data.
4. The server processes the request.
5. The server returns the weather data to the application.
6. The application displays the information to the user.  

In this example the weather application does not store the real-time weather data locally. It uses a weather API to request data from an external server and present it to the user.  

## How API works?
![api-image](https://github.com/gouriTD/Writing_Sample/blob/main/api-img.png)  

### APIs operate on a request–response model:

1. A client application sends a request to an API endpoint.
2. The API processes the request, often interacting with a server or database.
3. The server performs the required operation.
4. The API returns a structured response to the client.  

### Example  
A weather application requests weather data for a selected city:

1. The application sends a request to `/weather` endpoint.
2. The API forwards the request to the weather server.
3. The server processes the request and retrieves the required data.
4. The API returns the response in JSON format.

> <mark>**NOTE:** JSON (JavaScript Object Notation) is a standard format used for structuring API responses.</mark>

## Core components of an API  


| Component | Description |
| --------- | ----------- | 
| Endpoint | The URL where the API can be accessed. |
| Method | Specifies the action the API should perform.  Common operation types are:  **GET** (used to retrieve data), **POST** (used to send data), **PUT/PATCH** (used to update existing data), **DELETE** (used to remove data). |
| Headers | Provides extra information about the request or response, such as the data format or authentication details. |
| Parameters | Input values sent with a request, used to provide additional details, such as a city name or user ID. |
| Authentication | Verifies the identity of the user or application and ensures only authorized users have the access (for example, using an API key). |


## Types of APIs 
| Type         | Description              | Example                                     |
| ------------ | ------------------------ | ------------------------------------------  |
| **Web APIs** | Enables communication between web-based systems over HTTP/HTTPS network| *OpenWeather API, Google Maps API* |
| **Library APIs** | Allows developers to use predefined functions, provided by programming libraries | *jQuery (JavaScript), Pandas (Python)* |
| **Operating System APIs** | Enable applications to interact with system-level resources such as files or memory | *Windows API (Win32 API), POSIX API (Unix/Linux)* |
| **Remote APIs** | Allows communication with external systems over a network | *REST APIs over the Web, SOAP Remote API* |

## API Architectural Styles

### REST (Representational State Transfer)
- Uses standard HTTP methods
- Lightweight and widely adopted
- Typically returns JSON data

### SOAP (Simple Object Access Protocol)
- Protocol-based and highly structured
- Common in enterprise environments
- Strong emphasis on security and reliability

### GraphQL
- Query language for APIs
- Allows clients to request specific data
- Reduces over-fetching and under-fetching

## Simple API Example

**Request:**
``` http

GET https://api.weather.com/v1/weather?city=Bangalore&units=metric&apiKey=your_api_key
```

**Response:**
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
In this example:
1. A client requests weather data for Bangalore using metric units and includes an API key for authentication. 
2. The API receives and processes the request.
3. It retrieves the relevant data from the server, and returns it in JSON format. 
4. The application then uses this structured data to display weather information to the user.

## Benefits of using API  
APIs provide several advantages in modern software development:

- **Modularity:** Systems can be built as independent components
- **Scalability:** Services can grow without affecting the entire system
- **Efficiency:** Reduces development time by reusing existing services
- **Interoperability:** Enables communication across platforms and technologies  

## Conclusion  
APIs are a foundational component of modern software systems. By enabling structured communication between applications, they support scalability, integration, and rapid development.

A solid understanding of APIs is essential for developers, technical writers, and anyone involved in building or documenting software systems.



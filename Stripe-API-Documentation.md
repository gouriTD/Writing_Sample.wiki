> Note: This is a sample Stripe API documentation created to demonstrate how to structure and organize documentation for APIs.
## Introduction

The Stripe API is a collection of RESTful APIs, that enables developers to integrate online payment and financial services into their applications.

## How it works ?
All API requests are made over `HTTPS` protocol to the **base url**. 
```
https://api.stripe.com/
```
Requests are authenticated using the API key. After authentication, the Strip server processes the request and returns a JSON response with an appropriate `HTTP` status code.

Stripe APIs use standard HTTP methods such as:  

- GET – to retrieve resources
- POST – to create resources
- DELETE – to remove resources

> <mark>NOTE : Requests must provide an API key otherwise they would be rejected. </mark>

## Authentication
Follow the below steps for authentication:
1) Create an account on [https://dashboard.stripe.com](https://dashboard.stripe.com/)
2) On successful registration search for "API keys" in the search bar.
3) Navigate to Developer>API keys
4) Copy the `Secret key` from the 'Standard keys' section.

All API requests must include the `Secret key` in the Authorization header using Bearer token authentication.

### Example
``` https
Authorization: Bearer sk_test_key*********
```
## Functionalities
The Stripe API supports the following functionalities:
- Create, update, retrieve, delete, and generate account links for Accounts
- Create, list, and update Application Fee Refunds
- Retrieve the account balance
- Create, update, retrieve, delete, and list Coupons

### Balance
#### Overview
#### Endpoint
#### sample request
#### Request parameters
#### sample response
#### Response parameters
#### Response code
##### Success status code
##### Error codes

### Coupons 


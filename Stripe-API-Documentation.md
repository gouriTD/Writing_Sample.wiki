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

All API requests must include the `Secret key` in the Authorization header using `Bearer token` authentication.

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
This API retrieves the user's current balance. The response contains only data permitted by the provided API key.

#### Endpoint  
/v1/balance

#### sample request
`GET https://api.stripe.com/v1/balance`

#### Request parameters
##### Query Params  

| parameter | type | description | required |
| --------- | ---- | ----------- | -------- |
| expand[0] | string | Specifies which fields in the response should be expanded | optional |
| expand[1] | string | Specifies which fields in the response should be expanded | optional |

#### Example code  
``` curl
curl --location 'https://api.stripe.com//v1/balance' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: [[Authorization-masked-secret]]'
```
#### sample response

```JSON
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "usd"
            }
        ]
    }
}
```
#### Response parameters
| field | type | description |
| ------ | ---- | ----------- |
| object | string | type of data response holds, eg: balance |
| available | array | the current available balance, currency type of the account |
| livemode | boolean | active or inactive |
| refund_and_dispute_prefunding | object | additional information related to any refunds pending with the account | 

#### Response code
##### Success status code
**200** : Request received and processed successfully.
##### Error codes

**401** : No/invalide API Key provided.
**500** : Server error.

### Coupons 

This is a collection of APIs giving 

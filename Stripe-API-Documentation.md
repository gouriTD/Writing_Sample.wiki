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
```https
GET /v1/balance
```

#### Sample request
`GET https://api.stripe.com/v1/balance`

#### Request parameters
##### Query Params  

| Parameter | Type | Description | Required |
| --------- | ---- | ----------- | -------- |
| expand[0] | string | Specifies which fields in the response should be expanded | optional |
| expand[1] | string | Specifies which fields in the response should be expanded | optional |

#### Example code  
``` curl
curl --location 'https://api.stripe.com//v1/balance' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: [[Authorization-masked-secret]]'
```
#### Sample response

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
| Field | Type | Description |
| ------ | ---- | ----------- |
| object | string | response type, eg: balance |
| available | array | the current available balance, currency type and source |
| livemode | boolean | active or inactive |
| refund_and_dispute_prefunding | object | additional information related to any refunds pending with the account | 

#### Response code
##### Success status code
**200** : Request received and processed successfully.
##### Error codes

**401** : No/invalide API Key provided.  
**500** : Server error.

### Coupons 
This API collection enables users to:  
- List all available coupons
- Create a coupon
- Retrieve a coupon by its ID
- Update a coupon by its ID
- Delete a coupon by its ID

#### List all available coupons

This API lists available coupons to the user.

##### End point
```https
GET v1/coupons 
```
##### Sample request
```https
GET https://api.stripe.com/v1/coupons
```
##### Request parameter
###### Query params
Parameter | Type | Description
-- | -- | --
created[gt] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options.
created[gte] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options.
created[lt] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options.
created[lte] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options.
ending_before | string  | A cursor for pagination. Use the object ID to fetch the previous page of results.
starting_after | string  | A cursor for pagination. Use the object ID to fetch the next page of results.
limit |  integer | Limit the number of objects returned. Range: 1–100, default: 10.
expand[0] | string | Specifies which fields in the response should be expanded.
expand[1] | string  | Specifies which fields in the response should be expanded.

##### Example code
```curl
curl --location 'https://api.stripe.com//v1/coupons' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_test_***********'
```
##### Sample response
```JSON
{
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/coupons"
}
```
##### Response parameter

Parameter | Type | Description
-- | -- | --
object | string | The type of the returned object. In this case, "list" indicates a list of objects.
data | array | An array containing the returned coupon objects. Empty if no coupons are found.
has_more | boolean | Indicates if there are more objects available after this page. true means more pages exist.
url | string | The URL of the API endpoint used to retrieve this list.

##### Response code
###### Success code
**200** : Request successfully received and processed.

###### Error code
**401** : Unauthorized due to invalid / no API Key provided.  
**500** : Server error.

#### Create a coupon
Creates a new coupon and returns the unique `couponId` if the operation is successful.”

##### End point
##### Sample request
##### Request parameter
##### Example code
##### Sample response
##### Response parameter
##### Response code

#### Retrieve, delete a coupon by its ID

##### End point
##### Sample request
##### Request parameter
##### Example code
##### Sample response
##### Response parameter
##### Response code

#### Update a coupon by its ID

##### End point
##### Sample request
##### Request parameter
##### Example code
##### Sample response
##### Response parameter
##### Response code

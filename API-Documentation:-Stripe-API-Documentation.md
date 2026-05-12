> Note: This is a sample Stripe API documentation created to demonstrate how to structure and organize documentation for APIs.
# Table Of Content
1. [Introduction](#introduction)
2. [How It Works?](#how-it-works)
3. [Authentication](#authentication)
4. [Rate Limiting](#authentication)
5. [Functionalities](#functionalities)  
   5.1 [Balance](#balance)  
   5.2 [Coupons](#coupons)
## Introduction

The Stripe API is a collection of RESTful APIs, that enables developers to integrate online payment and financial services into their applications.

## How It Works?
All API requests are made over `HTTPS` protocol to the **base url**. 
```
https://api.stripe.com/
```
Requests are authenticated using the API key. After authentication, the Stripe server processes the request and returns a JSON response with an appropriate `HTTP` status code.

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
Authorization: Bearer sk_*********
```
## Rate Limiting  
The Stripe API enforces rate limits to ensure stability and fair usage across all consumers. When a rate limit is exceeded, the API returns a 429 Too Many Requests response.

### Limits
Stripe applies rate limits per secret key. The default limit is <mark>100 read requests per second</mark> and <mark>100 write requests per second in live mode</mark>. Test mode limits are lower.

### How to handle 429 responses
When you receive a 429 response, the API includes a Retry-After header indicating how many seconds to wait before retrying.

**Steps:**

1) Receive a 429 response.
2) Wait until the duration specified in the Retry-After header elapses.
3) Retry the request.
4) If another 429 is received, double the wait time before retrying again.
5) Repeat until the request succeeds or a maximum retry limit is reached.

### Sample 429 response
``` JSON
{
  "error": {
    "code": "rate_limit",
    "doc_url": "https://stripe.com/docs/error-codes/rate-limit",
    "message": "Too many requests hit the API too quickly.",
    "type": "invalid_request_error"
  }
}
```
### Response code
**429 :** Rate limit exceeded. Too many requests sent in a given timeframe.

## Functionalities
The Stripe API supports the following functionalities:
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
curl --location 'https://api.stripe.com/v1/balance' \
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

**401** : No/invalid API Key provided.  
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

##### Endpoint
```https
GET /v1/coupons 
```
##### Sample request
```https
GET https://api.stripe.com/v1/coupons
```
##### Request parameters
###### Query params
Parameter | Type | Description | Required |
-- | -- | --- | --- |
created[gt] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options. | optional |
created[gte] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options. | optional |
created[lt] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options. | optional |
created[lte] | integer  | Filter based on the object’s created field. The value can be a Unix timestamp string or a dictionary with query options. | optional |
ending_before | string  | A cursor for pagination. Use the object ID to fetch the previous page of results. | optional |
starting_after | string  | A cursor for pagination. Use the object ID to fetch the next page of results. | optional |
limit |  integer | Limit the number of objects returned. Range: 1–100, default: 10. | optional |
expand[0] | string | Specifies which fields in the response should be expanded. | optional |
expand[1] | string  | Specifies which fields in the response should be expanded. | optional |

##### Example code
```curl
curl --location 'https://api.stripe.com/v1/coupons' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_***********'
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
###### Success status code
**200** : Request successfully received and processed.

###### Error codes
**401** : Unauthorized due to invalid / no API Key provided.  
**500** : Server error.

#### Create a coupon
Creates a new coupon and returns the unique `couponId` if the operation is successful.

##### Endpoint
```https
POST /v1/coupons
```
##### Sample request
```https
POST https://api.stripe.com/v1/coupons
```
##### Request parameters
**Request body**
Parameter | Type | Description | Required |
--- | --- | --- | ---
amount_off | integer  | The fixed amount to discount, in the smallest currency unit (e.g., cents). | mandatory if `percent_off` not set |
applies_to[products][0] | string | The first product ID that the coupon applies to. | optional  |
applies_to[products][1] | string  | The second product ID that the coupon applies to. | optional  |
currency | string  | The currency code (e.g., "USD") for the amount_off. | mandatory if `amount_off` is set |
duration | string  | Specifies how long the coupon is valid (e.g., "once", "repeating", "forever"). | mandatory |
duration_in_months |  integer | Number of months the coupon applies if duration is "repeating". | mandatory if `duration` is "repeating" |
expand[0] | string | Field in the response to expand for additional details. | optional  |
expand[1] | string | Another field in the response to expand. | optional  |
id | string | The unique identifier for the coupon. | optional |
max_redemptions | integer  | Maximum number of times the coupon can be redeemed. | optional  |
name | string | The name of the coupon. | optional |
percent_off | number | The percentage discount applied by the coupon. | mandatory if `amount_off` not set |
redeem_by | unix_time | The timestamp after which the coupon can no longer be redeemed. | optional |

##### Example code
```curl
curl --location --request POST 'https://api.stripe.com/v1/coupons' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_*******************'
```
##### Sample response
```JSON
{
  "id": "coup_12345",
  "object": "coupon",
  "amount_off": null, 
  "currency": "USD",
  "percent_off": 20,
  "duration": "repeating",
  "duration_in_months": 3,
  "max_redemptions": 100,
  "redeem_by": 1735689600,
  "name": "Spring Sale",
  "applies_to": {
    "products": ["prod_001", "prod_002"]
  },
  "expand": ["customer", "promotion"]
}
```
##### Response parameter

Parameter | Type | Description
-- | -- | --
id | string | Unique identifier for the coupon.
object | string | Type of object; in this case, "coupon".
amount_off | integer | Flat discount amount in the smallest currency unit (e.g., cents).
currency | string | Currency code for amount_off (e.g., "USD").
percent_off | number | Percentage discount applied by the coupon.
duration | string | Duration type: "once", "repeating", or "forever".
duration_in_months | integer | Number of months the coupon applies if duration is "repeating".
max_redemptions | integer | Maximum number of times the coupon can be redeemed.
redeem_by | unix-time | Timestamp after which the coupon can no longer be redeemed.
name | string | Human-readable name of the coupon.
applies_to.products | array | List of product IDs the coupon applies to.
expand | array | List of response fields that can be expanded.

##### Response code
###### Success status code
**200** : Request successfully received and processed.

###### Error code
**400** : Bad request.  
**500** : Server error.

#### Retrieve, delete a coupon by its ID
These API endpoints retrieves and deletes coupon by their ID.

##### Endpoint
```https
GET /v1/coupons/:couponID - retrieves coupon
DELETE /v1/coupons/:couponID - deletes coupon
```
##### Sample request
```https
GET https://api.stripe.com/v1/coupons/:couponID 
DELETE https://api.stripe.com/v1/coupons/:couponID
```
##### Request parameters
###### Path params
Param | Type | Description | required |
----- | ---- | ----------- | -------- |
couponID | string | coupon's ID | mandatory |

##### Example code
```curl
- Retrieve coupon
curl --location 'https://api.stripe.com/v1/coupons/<string>' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_**********'


- Delete coupon
curl --location --request DELETE 'https://api.stripe.com/v1/coupons/<string>' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_***********'
```
##### Sample response
```JSON
- Retrieve coupon
{
  "id": "SUMMER20",
  "object": "coupon",
  "amount_off": null,
  "created": 1715000000,
  "currency": null,
  "duration": "repeating",
  "duration_in_months": 3,
  "livemode": false,
  "max_redemptions": 100,
  "metadata": {
    "campaign": "summer_promo_2024"
  },
  "name": "Summer 20% Off",
  "percent_off": 20.0,
  "redeem_by": 1735689600,
  "times_redeemed": 42,
  "valid": true
}
```  

```JSON
- Delete coupon
{
   "code": "success",
   "message": "request successful"  
}
```
##### Response code
###### Success status code
**200** : Request received and processed successfully.

###### Error codes
**404** : Coupon not found.  
**500** : Server error. 

#### Update a coupon by its ID
This API updates the details of a coupon specified by its `couponId`.

##### Endpoint
```https
POST /v1/coupons/:coupon
```
##### Sample request
```https
POST https://api.stripe.com/v1/coupons/:couponID
```
##### Request parameters
###### Path param
Param | Type | Description | Required |
----- | ---- | ----------- | -------- |
couponID | string | coupon's ID | mandatory |

###### Body
Parameter | Type | Description | Required |
-- | -- | -- | --
expand[0] | string | Specifies a response field to expand for additional details. | optional |
expand[1] | string | Specifies another response field to expand in the response. | optional |
name | string | The name of the coupon. | optional |

> All the fields for **Update** payload are optional. To make the request meaningful provide at least one field value.

##### Example code
```curl
curl --location --request POST 'https://api.stripe.com/v1/coupons/<string>' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Authorization: Bearer sk_***************'
```
##### Sample response
```JSON
{
  "id": "SUMMER20",
  "object": "coupon",
  "amount_off": null,
  "created": 1715000000,
  "currency": null,
  "duration": "repeating",
  "duration_in_months": 3,
  "livemode": false,
  "max_redemptions": 100,
  "metadata": {
    "campaign": "summer_promo_2024"
  },
  "name": "Summer 20% Off — Updated",
  "percent_off": 20.0,
  "redeem_by": 1735689600,
  "times_redeemed": 42,
  "valid": true
}
```
> Here **Update** endpoint only updates the name field of the coupon.  

##### Response code
###### Success status code
**200** : Request received and processed successfully.

###### Error codes
**404** : Coupon not found.  
**500** : Server error. 

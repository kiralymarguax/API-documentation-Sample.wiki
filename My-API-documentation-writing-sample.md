This is the Technical Writing Portfolio

# Sample Stripe API Documentation
## Introduction
 > What is Stripe; What is this API all about; ... Finance Management of Online Stores...
## How to connect to the Stripe API
 >  To connect to the Stripe API you need to use the https://api.stripe.com base URL.
You also need to register your account on stripe.com, to be able to get full access.
## How to Authenticate to the stripe API
Use the search engine provided on the stripe website, type in the API key
Select from the option Developers API Key
In the "Standard Keys" field Under Name, You will see Secret Key
Click on the Reveal test Key under TOKEN
Stripe API supports the following types of Auth
1. Bearer Token eg "Authorization: Bearer sk_test_51MNfMyJEqFvxd9dFj1YnRCmwHvQEh9yzuFEEZ5btOIjRlCB4lnWWcL6xON5lYZ1QR83o428s0sDx0fmAHThIcioe00KpJITNjD" instead of -u sk_test_51MNfMyJEqFvxd9dFj1YnRCmwHvQEh9yzuFEEZ5btOIjRlCB4lnWWcL6xON5lYZ1QR83o428s0sDx0fmAHThIcioe00KpJITNjD.

## Requests and Responses for the stripe API
Requests are; Curl, Python, Java, Ruby etc
Response are; Curl, Python, Java, Ruby etc

## Functionality
You can use it to perform the following processes
1. check the balance on your credit card
2. perform transactions
3. deal with disputes
4. Create files  
5. Make Refunds

## Balance 
You can use the balance request to find out the amount available on your credit card limit

`GET `Operation is possible only for this request!

`{{baseUrl}}/v1/balance_transactions/:id`

Responses will return under the code 

 Response code: `200 OK`

 Example {
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}

### Parameters:
 Parameter 1  when to use 
> The parameter is Query
> It is optional
 


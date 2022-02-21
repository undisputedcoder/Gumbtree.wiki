# Sellers

A seller is the person posting an ad for a particular item(s). All the endpoints are listed below.

## Create Seller

Create a seller.

**Request**

`/seller`

**Response**

`201 Created`

## Get Seller

Create a listing of all the listings posted

**Request**

`/seller/{id}`

**Response**
```json
{
  "id": 0,
  "name": "string",
  "email": "user@example.com",
  "rating": 0,
  "location": "string",
  "joined": "2022-02-21T13:57:58.209Z"
}
```

## Login

Login as a seller with an email and password.

**Endpoint**

`/seller/login`

**Response**

`200 Ok`

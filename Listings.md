# Listings

A listing is the equivalent of posting an ad for a particular item(s). All the endpoints are listed below.

## Get Listing

Retrieve a single listing.

**Request**

`/listings/{id}`

**Response**
```json
{
    "id": 0,
    "name": "string",
    "price": 0,
    "condition": "string",
    "listed": "2019-08-24T14:15:22Z",
    "seller": {
      "id": 0,
      "name": "string",
      "email": "user@example.com",
      "rating": 0,
      "location": "string",
      "joined": "2019-08-24T14:15:22Z"
}
```

## Get Listings

Create a listing of all the listings posted

**Request**

`/listings`

**Response**
```json
[
  {
    "id": 0,
    "name": "string",
    "price": 0,
    "condition": "string",
    "listed": "2019-08-24T14:15:22Z",
    "seller": {
      "id": 0,
      "name": "string",
      "email": "user@example.com",
      "rating": 0,
      "location": "string",
      "joined": "2019-08-24T14:15:22Z"
    }
  }
]
```

## Create Listing

Post a listing with the relevant details of the item.

**Request**

`/listings`

**Response**

`201 Created`

## Update Listing

Update the details of the item in the listing .

**Request**

`/listings/{id}`

**Response**

`200 Ok`

## Delete Listing

Delete a listing.

**Request**

`/listings/{id}`

**Response**

`204 No Content`
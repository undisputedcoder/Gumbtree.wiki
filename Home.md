# Welcome to the Gumbtree wiki!

The wiki contains a list of all the endpoints of the API.

* **Listings**

| Name         |  HTTP  | Path           | Overview |
|--------------|:------:|----------------|----------|
| [get_listing ](https://github.com/undisputedcoder/Gumbtree/wiki)| GET    | /listings/{id} | Retrieve a single listing         |
| [get_listings ](https://github.com/undisputedcoder/Gumbtree/wiki)| GET    | /listings      | Create a listing of all the listings posted         |
| [create_listing ](https://github.com/undisputedcoder/Gumbtree/wiki)| POST| /listings      | Post a listing         |
| [update_listing ](https://github.com/undisputedcoder/Gumbtree/wiki)| PUT| /listings/{id} | Update the details of the item in the listing         |
| [delete_listing ](https://github.com/undisputedcoder/Gumbtree/wiki)| DELETE | /listings/{id} | Delete a listing         |

* **Seller**

| Name         |  HTTP  | Path           | Overview |
|--------------|:------:|----------------|----------|
| [create_seller](https://github.com/undisputedcoder/Gumbtree/wiki/Sellers)| POST    | /seller/{id} | Create a seller         |
| [get_seller](https://github.com/undisputedcoder/Gumbtree/wiki/Sellers)| GET    | /seller      | Get a list of all the listings posted        |
| [create_seller](https://github.com/undisputedcoder/Gumbtree/wiki/Sellers)| POST    | /login | Login as a seller with an email and password         |
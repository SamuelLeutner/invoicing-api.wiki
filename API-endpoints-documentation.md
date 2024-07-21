**# Health API

## [GET /ping]

* Returns the server status.
* Response:
* Body:
```
{
    "status": "Server running on: 3009 ✅"
}
```

# Users

## Create a new user [POST /register]

* Parameters:
* **name**: Name of the user
* **email**: Email of the user
* **type**: Type of the user
* **password**: Password of the user
* **passwordConfirmation**: Password confirmation of the user
* Request type: application/json

```
{
    "userName": "John Doe",
    "email": "johndoe@test.com",
    "type" : "admin",
    "password": "SecurePassword123!",
    "passwordConfirmation": "SecurePassword123!"
}
```

* Response:
* Body:
```
{
    "user": {
        "_id": "6601bb1c8973ac64b305449e",
        "userName": "John Doe",
        "email": "johndoe@test.com",
        "password": "$2b$10$5w5gHRjk4kiS2JrmrTwaEuZrjOd.kDKOHqvELXM7lH.svvNUm7kPy",
        "type": "admin",
        "products": [],
        "__v": 0,
        "apiToken": "ebed88d4-7f58-4b48-87e9-2a0bd90c5851"
    }
}
```

## Authenticate a user [POST /login]

* Parameters:
* **email**: Email of the user
* **password**: Password of the user
* Request type: application/json

```
{
    "email": "johndoe@test.com",
    "password": "SecurePassword123!"
}
```

* Response:
* Body:
```
{
    "user": {
        "_id": "6601bb1c8973ac64b305449e",
        "userName": "John Doe",
        "email": "johndoe@test.com",
        "password": "$2b$10$5w5gHRjk4kiS2JrmrTwaEuZrjOd.kDKOHqvELXM7lH.svvNUm7kPy",
        "type": "admin",
        "products": [],
        "__v": 0,
        "apiToken": "ebed88d4-7f58-4b48-87e9-2a0bd90c5851"
    }
}
```

## Send email to change password [POST /change-password]

* Parameters:
* **email**: Email of the user
* Request type: application/json

```
{
    "email": "johndoe@test.com",
}
```

* Response:
* Body: 204 No Content

## Change password [POST /change-password/temporary_token=:token]

* Parameters:
* **newPassword**: New password of the user
* **newPasswordConfirmation**: New password confirmation of the user
* Request type: application/json

```
{
    "newPassword" : "Change123!",
    "newPasswordConfirmation" : "Change123!"
}
```

# Routes with authentication

# Products

## Get all products [GET /product]

* Response:
* Body:
```
{
    "items": [
        {
            "_id": "669c1b7af5274618f926a0e6",
            "name": "Product 001",
            "price": 180,
            "quantity": 234525343,
            "user_id": "669c1b62f5274618f926a0de",
            "created_at": "2024-07-20T20:18:02.937Z",
            "updated_at": "2024-07-20T20:18:02.937Z",
            "__v": 0
        },
        {
            "_id": "669c1b87f5274618f926a0ec",
            "name": "Product 2",
            "price": 100,
            "quantity": 10,
            "user_id": "669c1b62f5274618f926a0de",
            "created_at": "2024-07-20T20:18:15.681Z",
            "updated_at": "2024-07-20T20:18:15.681Z",
            "__v": 0
        }
    ]
}
```

## Get a specific product [GET /product/:_id]

* Response:
* Body:
```
{
    "item": {
        "_id": "669c41f81e10a66d4c90c64b",
        "name": "Product 2",
        "price": 100,
        "quantity": 10,
        "user_id": "66941bafcfa076e7080a2c20",
        "created_at": "2024-07-20T23:02:16.533Z",
        "updated_at": "2024-07-20T23:02:16.533Z",
        "__v": 0
    }
}
```

## Create a new product [POST /product]

* Parameters:
* **name**: Name of the product
* **price**: Price of the product
* **quantity**: Quantity of the product
* Request type: application/json

```
{
    "name": "Product 1",
    "price": 100,
    "quantity": 10
}
```

* Response:
* Body:
```
{
    "name": "Product 1",
    "price": 100,
    "quantity": 10,
    "user_id": "66941bafcfa076e7080a2c20",
    "_id": "669c41f81e10a66d4c90c64b",
    "created_at": "2024-07-20T23:02:16.533Z",
    "updated_at": "2024-07-20T23:02:16.533Z",
    "__v": 0
}
```

## Update a specific product [PUT /product/:_id]

* Parameters:
* **name**: Name of the product
* **price**: Price of the product
* **quantity**: Quantity of the product
* Request type: application/json

```
{
    "name": "New Product",
    "price": 10,
    "quantity": 10
}
```

* Response: 204

## Delete a specific product [DELETE /product/:_id]

* Response: 204

# Invoices

## Get all invoices [GET /invoice]

* Response:
* Body:
```
{
    "items": [
        {
        "_id": "669c33639a7bcac41433eaa3",
        "products": [
            {
                "id": "669c1b7af5274618f926a0e6",
                "name": "Product 01",
                "quantity": 2
            },
            {
                "id": "669c1b87f5274618f926a0ec",
                "name": "Product 02",
                "quantity": 2
            }
        ],
        "payment_status": "unpaid",
        "user_id": "66941bafcfa076e7080a2c20",
        "created_at": "2024-07-20T22:00:03.854Z",
        "updated_at": "2024-07-20T22:00:03.854Z",
        "__v": 0
        }
    ]
}
```

## Get a specific invoice [GET /invoice/:_id]

* Response:
* Body:
```
{
    "item": {
        "_id": "669c33639a7bcac41433eaa3",
        "products": [
            {
                "id": "669c1b7af5274618f926a0e6",
                "name": "Product 01",
                "quantity": 2
            },
            {
                "id": "669c1b87f5274618f926a0ec",
                "name": "Product 02",
                "quantity": 2
            }
        ],
        "payment_status": "unpaid",
        "user_id": "66941bafcfa076e7080a2c20",
        "created_at": "2024-07-20T22:00:03.854Z",
        "updated_at": "2024-07-20T22:00:03.854Z",
        "__v": 0
    }
}
```

## Create a new invoice [POST /invoice]

* Parameters:
* **products**: Array of products
* **email**: User id
* **total**: Total of the invoice
* Request type: application/json

```
{
    "products": [
        {
            "id": "669c1b7af5274618f926a0e6",
            "name": "Product 01",
            "quantity": 2
        },
        {
            "id": "669c1b87f5274618f926a0ec",
            "name": "Product 02",
            "quantity": 2
        }
    ]
}
```

* Response:
* Body:
```
{
    "products": [
        {
            "id": "669c1b7af5274618f926a0e6",
            "name": "Product 01",
            "quantity": 2
        },
        {
            "id": "669c1b87f5274618f926a0ec",
            "name": "Product 02",
            "quantity": 2
        }
    ],
    "payment_status": "unpaid",
    "user_id": "66941bafcfa076e7080a2c20",
    "_id": "669c33639a7bcac41433eaa3",
    "created_at": "2024-07-20T22:00:03.854Z",
    "updated_at": "2024-07-20T22:00:03.854Z",
    "__v": 0
}
```

## Update a specific invoice [PUT /invoice/:_id]

* Parameters:
* **products**: Array of products
* **email**: User id

* Request type: application/json

```
{
    "payment_status": "paid",
    "products": [
        {
            "id": "669c1b7af5274618f926a0e6",
            "name": "Product 1",
            "quantity": 2
        }
    ]
}
```

* Response: 204

## Delete a specific invoice [DELETE /invoice/:_id]

* Response: 204
# Health API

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
    [
      {
          "_id": "5f4f4b1c8973ac64b305449e",
          "name": "Product 1",
          "price": 100,
          "quantity": 10,
          "created_at": "2020-09-02T18:23:21.881Z",
          "updated_at": "2020-09-02T18:23:21.881Z"
      },
      {
          "_id": "5f4f4b1c8973ac64b305449f",
          "name": "Product 2",
          "price": 200,
          "quantity": 20,
          "created_at": "2020-09-02T18:23:21.882Z",
          "updated_at": "2020-09-02T18:23:21.882Z"
      }
    ]
    ```

## Get a specific product [GET /product/:_id]

* Response:
    * Body:
    ```
    {
      "_id": "5f4f4b1c8973ac64b305449e",
      "name": "Product 1",
      "price": 100,
      "quantity": 10,
      "created_at": "2020-09-02T18:23:21.881Z",
      "updated_at": "2020-09-02T18:23:21.881Z"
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
      "_id": "5f4f4b1c8973ac64b305449e",
      "name": "Product 1",
      "price": 100,
      "quantity": 10,
      "created_at": "2020-09-02T18:23:21.881Z",
      "updated_at": "2020-09-02T18:23:21.881Z"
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
    "name": "Product 1",
    "price": 100,
    "quantity": 10
}
```

* Response:
    * Body:
    ```
    {
        "message": "Product updated."
    }
    ```

## Delete a specific product [DELETE /product/:_id]

* Response:
    * Body:
    ```
    {
        "message": "Product deleted."
    }
    ```

# Invoices

## Get all invoices [GET /invoice]

* Response:
    * Body:
    ```
    [
      {
          "_id": "5f4f4b1c8973ac64b305449e",
          "products": [
              {
                  "product_name": "Product 1",
                  "quantity": 2
              }
          ],
          "email": "johndoe@test.com",
          "total": 200,
          "created_at": "2020-09-02T18:23:21.881Z",
          "updated_at": "2020-09-02T18:23:21.881Z"
      },
      {
          "_id": "5f4f4b1c8973ac64b305449f",
          "products": [
              {
                  "product_name": "Product 2",
                  "quantity": 3
              }
          ],
          "email": "johndoe@test.com",
          "total": 600,
          "created_at": "2020-09-02T18:23:21.882Z",
          "updated_at": "2020-09-02T18:23:21.882Z"
      }
    ]
    ```

## Get a specific invoice [GET /invoice/:_id]

* Response:
    * Body:
    ```
    {
      "_id": "5f4f4b1c8973ac64b305449e",
      "products": [
          {
              "product_name": "Product 1",
              "quantity": 2
          }
      ],
      "email": "johndoe@test.com",
      "total": 200,
      "created_at": "2020-09-02T18:23:21.881Z",
      "updated_at": "2020-09-02T18:23:21.881Z"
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
            "product_name": "Product 1",
            "quantity": 2
        }
    ],
    "email": "johndoe@test.com",
}
```

* Response:
    * Body:
    ```
    {
      "_id": "5f4f4b1c8973ac64b305449e",
      "products": [
          {
              "product_name": "Product 1",
              "quantity": 2
          }
      ],
      "email": "johndoe@test.com",
      "created_at": "2020-09-02T18:23:21.881Z",
      "updated_at": "2020-09-02T18:23:21.881Z"
    }
    ```

## Update a specific invoice [PUT /invoice/:_id]

* Parameters:
    * **products**: Array of products
    * **email**: User id

* Request type: application/json

```
{
    "products": [
        {
            "product_name": "Medication",
            "quantity": 4
        }
    ],
    "email": "johndoe@test.com",
}
```

* Response:
    * Body:
    ```
    {
        "message": "Invoice updated."
    }
    ```

## Delete a specific invoice [DELETE /invoice/:_id]

* Response:
    * Body:
    ```
    {
        "message": "Invoice deleted."
    }
    ```

# Payment Management

## Get all payments [GET /payment]

* Response:
    * Body:
      ```
      [
        {
            "_id": "5f4f4b1c8973ac64b305449e",
            "invoice_id": "5f4f4b1c8973ac64b305449e",
            "payment_method": "credit_card",
            "total": 200,
            "created_at": "2020-09-02T18:23:21.881Z",
            "updated_at": "2020-09-02T18:23:21.881Z"
        },
        {
            "_id": "5f4f4b1c8973ac64b305449f",
            "invoice_id": "5f4f4b1c8973ac64b305449f",
            "payment_method": "credit_card",
            "total": 600,
            "created_at": "2020-09-02T18:23:21.882Z",
            "updated_at": "2020-09-02T18:23:21.882Z"
        }
      ]
      ```

## Get a specific payment [GET /payment/:_id]

* Response:
    * Body:
      ```
      {
        "_id": "5f4f4b1c8973ac64b305449e",
        "invoice_id": "5f4f4b1c8973ac64b305449e",
        "payment_method": "credit_card",
        "total": 200,
        "created_at": "2020-09-02T18:23:21.881Z",
        "updated_at": "2020-09-02T18:23:21.881Z"
      }
      ```

## Create a new payment [POST /payment]

* Parameters:
    * **invoice_id**: Invoice id
    * **payment_method**: Payment method
    * **total**: Total of the payment
* Request type: application/json

    ```
    {
        "invoice_id": "5f4f4b1c8973ac64b305449e",
        "payment_method": "credit_card",
    }
    ```

* Response:
    * Body:
        ```
        {
          "_id": "5f4f4b1c8973ac64b305449e",
          "invoice_id": "5f4f4b1c8973ac64b305449e",
          "payment_method": "credit_card",
          "total": 200,
          "created_at": "2020-09-02T18:23:21.881Z",
          "updated_at": "2020-09-02T18:23:21.881Z"
        }
        ```

## Update a specific payment [PUT /payment/:_id]

* Parameters:
    * **invoice_id**: Invoice id
    * **payment_method**: Payment method

* Request type: application/json

    ```
    {
        "invoice_id": "5f4f4b1c8973ac64b305449e",
        "payment_method": "credit_card",
    }
    ```

* Response:
* Body:
    ```
    {
        "message": "Payment updated."
    }
    ```

## Delete a specific payment [DELETE /payment/:_id]

* Response:
    * Body:
    ```
    {
        "message": "Payment deleted."
    }
    ```

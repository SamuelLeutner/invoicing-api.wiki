### Usage

This project includes the following endpoints:

### Health
- `GET /ping`: Returns the server status.

### User Management
- `POST /login`: Authenticates a user.
- `POST /register`: Registers a new user.
- `POST /change-password`: Sends a password change request.
- `POST /change-password/temporary_token=:token`: Changes the user's password.

### Routes with authentication

### Product Management
- `GET /product/`: Returns all products (authentication required).
- `GET /product/:_id`: Returns a specific product (authentication required).
- `POST /product/`: Creates a new product (authentication required).
- `PUT /product/:_id`: Updates a specific product (authentication required).
- `DELETE /product/:_id`: Deletes a specific product (authentication required).

### Invoice Management
- `GET /invoice/`: Returns all invoices (authentication required).
- `GET /invoice/:_id`: Returns a specific invoice (authentication required).
- `POST /invoice/`: Creates a new invoice (authentication required).
- `PUT /invoice/:_id`: Updates a specific invoice (authentication required).
- `DELETE /invoice/:_id`: Deletes a specific invoice (authentication required).

### Payment Management
- `GET /payment/`: Returns all payments (authentication required).
- `GET /payment/:_id`: Returns a specific payment (authentication required).
- `POST /payment/`: Creates a new payment (authentication required).
- `PUT /payment/:_id`: Updates a specific payment (authentication required).
- `DELETE /payment/:_id`: Deletes a specific payment (authentication required).

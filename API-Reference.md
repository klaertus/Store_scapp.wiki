## User Service

### Overview

This service provides endpoints for user management, including user creation, authentication, token validation, user level checking, and admin role assignment.

### Base URL

**`http://[hostname]`**

### Endpoints

1. **Create User**
    - **URL**: **`/user/create/`**
    - **Method**: **`POST`**
    - **Body**:
        - **`username`**: String (required)
        - **`password`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: [token] }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: [error message] }`**
    - **Description**: Creates a new user. If it's the first user, the user will be an admin.
2. **Authenticate User**
    - **URL**: **`/user/authenticate/`**
    - **Method**: **`POST`**
    - **Body**:
        - **`username`**: String (required)
        - **`password`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <token> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**: Authenticates a user and returns a token.
3. **Validate Token**
    - **URL**: **`/user/validate/`**
    - **Method**: **`GET`**
    - **Query Parameters**:
        - **`token`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <username> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**: Validates a user's token, ie decoded the token and check if the username exist in the database
4. **Check User Level**
    - **URL**: **`/user/level/`**
    - **Method**: **`GET`**
    - **Query Parameters**:
        - **`token`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <user level> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**: Checks the user level (0 is guest, 1 is normal user, 2 is admin).
5. **Set User as Admin**
    - **URL**: **`/user/setAdmin/`**
    - **Method**: **`PUT`**
    - **Query Parameters**:
        - **`token`**: String (required)
    - **Body**:
        - **`username`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <confirmation message> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**: Sets a specified user as an admin.

***

## Cart Service

### Overview

This service provides endpoints for cart management, including cart creation, adding items, 

### Base URL

**`http://[hostname]`**

### Endpoints

1. **Get Cart**
    - **URL**: **`/cart/get/`**
    - **Method**: **`GET`**
    - **Query Parameters**:
        - **`token`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <cart content> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**: Retrieves the cart details associated with the provided token. If no token submitted, or the token is invalid, an 403 error is returned.
2. **Create Cart**
    - **URL**: **`/cart/create/`**
    - **Method**: **`POST`**
    - **Query Parameters**:
        - **`token`**: String (required)
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: <empty cart> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', result: <error message> }`**
    - **Description**:  Creates a new cart for the user associated with the provided token. If no token submitted, or the token is invalid, an 403 error is returned.
3. **Update Cart**
    - **Method**: PUT
    - **Endpoint**: **`/cart/update/`**
    - **Query Parameters**:
        - **`token`** (string): Authentication token.
    - **Request Body**:
        - **`items`** (Array): List of items to update in the cart.
    - **Success Response**:
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', response: <UpdateConfirmation> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Updates the entire content of the cart with the provided list of items.
4. **Add Item to Cart**
    - **Method**: PUT
    - **Endpoint**: **`/cart/add/`**
    - **Query Parameters**:
        - **`token`** (string): Authentication token.
    - **Request Body**:
        - **`item`** (Object): Item details to add to the cart.
    - **Success Response**:
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', response: <AddItemConfirmation> }`**
    - **Error Response**:
        - **Code**: 404 Not Found
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Adds a specific item to the cart.

## Notes

- The `items` Array object is simply a list of **`item`** objects.
- The **`item`** JSON object is used in the "Add Item to Cart" endpoint of the Cart Service API. It contains the following attributes:
    1. **`id`** (Integer):
        - Represents the unique identifier for the item.
        - Example: **`2`**
    2. **`name`** (String):
        - Describes the name of the item.
        - Example: **`"Cauliflower"`**
    3. **`price`** (Float):
        - Indicates the price of the item.
        - It should be a numeric value representing the cost, possibly to two decimal places.
        - Example: **`6.3`**
    4. **`image`** (URL String):
        - Provides a link to an image of the item.
        - This should be a fully qualified URL pointing to an image resource.
        - Example: **`"https://res.cloudinary.com/sivadass/image/upload/v1493620046/dummy-products/cauliflower.jpg"`**
    5. **`category`** (String):
        - Specifies the category to which the item belongs.
        - It helps in classifying the item, for instance, into types like 'Vegetables', 'Fruits', 'Dairy', etc.
        - Example: **`"Vegetables"`**
    6. **`quantity`** (Integer):
        - Denotes the number of units of the item to be added to the cart.
        - It should be a positive integer indicating how many units of the item are being added.
        - Example: **`1`**
***

## Log Service

### Overview

This service provides endpoints for cart management, including cart creation, adding items, 

### Base URL

**`http://[hostname]`**

### Endpoints

1. **Create Log** 
    - **Method**: POST
    - **Endpoint**: **`/log/create/`**
    - **Query Parameters**:
        - **`token`** (String): Authentication token (optionnal, if not the log will be register as guest).
    - **Request Body**:
        - **`timestamp`** (String/Date): Time at which the log was created.
        - **`service`** (String): Service linked to the event.
        - **`type`** (String): Log type (e.g., ERROR, INFO).
        - **`operation`** (String): Specific operation or event type.
        - **`details`** (String): Detailed message or description of the event.
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', response: <true> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
2. **Get Logs**
    - **Method**: GET
    - **Endpoint**: **`/log/`**
    - **Query Parameters**:
        - **`token`** (String): Authentication token (it must be an admin token)
        - **`username`** (String): Username to filter logs.
        - **`level`** (String): User level (0 for guests,1 for users, 2 for admins )
        - **`type`** (String): Type of log (e.g., INFO, ERROR).
        - **`service`** (String): The name of the service related to the log.
        - **`operation`** (String): Specific operation or event type.
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', response: <List of logs> }`**
    - **Error Response**:
        - **Code**: **`403 Forbidden`**
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**

***

## Order Service

### Overview

This service provides endpoints for managing orders, including creating new orders and retrieving order history.

### Base URL

**`http://[hostname]`**

### Endpoints

1. **Create Order**
    - **URL**: **`/order/create/`**
    - **Method**: **`POST`**
    - **Query Parameters**:
        - **`token`**: String (required) - Token for user authentication.
    - **Body**:
        - **`checkout`**: Object (required) - Contains checkout information for the order.
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: [order details] }`**
    - **Error Response**:
        - **Code**: **`409 Conflict`**
        - **Content**: **`{ status: 'error', result: [error message] }`**
    - **Description**: Creates a new order with the given checkout details.
    
2. **Get Order History**
    - **URL**: **`/order/get/`**
    - **Method**: **`GET`**
    - **Query Parameters**:
        - **`token`**: String (required) - Token for user authentication.
    - **Success Response**:
        - **Code**: **`200 OK`**
        - **Content**: **`{ status: 'success', result: [order history] }`**
    - **Error Response**:
        - **Code**: **`409 Conflict`**
        - **Content**: **`{ status: 'error', result: [error message] }`**
    - **Description**: Retrieves the history of orders associated with the user.

### Notes

- The **`checkout`**JSON object is used in the "Create Order" endpoint of the Order Service. It contains the following attributes:
    1. **`items`**: (Array) 
        - List of items in the cart
        - see `items` in Cart Service
    2. **`extras`**: (Object)
        - Additional information about the order
        - Contains :
            - **`totalQuantity`**: (Integer) : Total quantity of items.
            - **`totalPrice`**: (Float) :  Total price of the order.
            - **`date`**: (String) : Date of the order  (e.g., 'dd/mm/yyyy').


***

## Product Service

### Overview

This service offers a range of endpoints for managing product items, including creating, deleting, updating items, initializing orders with pre-defined data, and listing all items.

### Base URL

**`http://[hostname]`**

### Endpoints

1. **Create Item**
    - **URL**: **`/product/createItem/`**
    - **Method**: `POST`
    - **Query Parameters:**
        - **`token`** (String)
    - **Request Body**:
        - **`name`**: String (required)
        - **`price`**: Float (required)
        - **`image`**: URL String (required)
        - **`category`**: String (required)
    - **Success Response**:
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', item: <ItemDetails> }`**
    - **Error Response**:
        - **Code**: `403 Forbidden`
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Creates a new item with the provided details.
2. **Delete Item**
    - **URL:** **`/product/delItem/`**
    - **Method**: POST
    - **Query Parameters**: **`token`** (String)
    - **Request Body**:
        - **`id`**: Integer (required)
    - **Success Response**:
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', message: 'Item deleted successfully' }`**
    - **Error Response:**
        - **Code**: `403 Forbidden`
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Deletes an item with the specified ID.
3. **Update Item**
    - URL: **`/product/updateItem/`**
    - Method: POST
    - Query Parameters: **`token`** (String)
    - Request Body:
        - **`id`**: Integer (required)
        - **`name`**: String
        - **`price`**: Float
        - **`image`**: URL String
    - Success Response:
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', message: 'Item updated successfully', result: <UpdateDetails> }`**
    - Error Response:
        - **Code**: `403 Forbidden`
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Updates an existing item with new details.
4. **Initialize Order with Pre-defined Data**
    - **URL**: **`/product/initOrder/`**
    - **Method**: `POST`
    - No Parameters
    - **Success Response**:
        - **Code**: 200 OK
        - **Content**: **`{ status: 'success', message: 'Data inserted successfully' }`**
    - **Error Response:**
        - **Code**: `403 Forbidden`
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Inserts a predefined set of items into the database. Useful for initializing the service with starter data.
5. **List Items**
    - **URL**: **`/product/items/`**
    - **Method**: `GET`
    - **No Parameters**
    - **Success Response:**
        - **Code**: `200 OK`
        - **Content**: **`{ status: 'success', items: <ArrayOfItemDetails> }`**
    - **Error Response:**
        - **Code**: `403 Forbidden`
        - **Content**: **`{ status: 'error', message: <ErrorMessage> }`**
    - **Description**: Retrieves a list of all items categorized by their type.

### Notes

- The **`token`** parameter is used for authentication and is required for most operations.
- The **`item`** object in responses typically includes **`id`**, **`name`**, **`price`**, **`image`**, and **`category`**.
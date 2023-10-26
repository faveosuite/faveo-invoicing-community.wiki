# Architecture Overview

     ![Screen Shot 2023-10-26 at 11 11 13 AM](https://github.com/ladybirdweb/agora-invoicing-community/assets/79452740/fab66931-a977-4b75-b9c8-e254b0a89b75)

  Yes now Let's get an overview of how the communication between these applications happens. Few models will have to work in tandem for this handshake between architectures to work as expected but it's simple

Step 1: The client makes a request on to Agora invoicing that it could be creating a new cloud, changing domain etc.

Step 2: Once this request is received by Agora invoicing it will process the data perform a few actions and then pass the request on to the Agora license manager, This is mainly an event where the request is sent Agora license manager and it will perform the necessary actions like creating a license, editing a license etc.  

Step 3: Once the step 2 event is fired, agora invoicing tries to communicate with your cloud model or self-hosted model, And the billing sends the data in a particular format and these formats are mentioned in various APIs given below.

Step 4: Now this step does whatever action you have defined in your model. In our case, it was database creation, S3 bucket creation etc.

Step 5: Once those actions are done step 5 is optional if you have changes and updation to be done on the license manager you should trigger that from your application. 

Step 6: Agora license manager will provide certain content headers and these headers will tell you if the action was a success or a failure

Step 7: If all this is done well Agora Invoicing gets a positive response with formatted data and the response format that Agora Invoicing accepts is given in various APIs mentioned below.

Step 8: Billing then formats this data further and then performs if any action is pending and then shows an appropriate response to the client



# 1. Tenant Creation API

**Endpoint**

- **URL:** `/create/tenant`
- **Method:** POST

**Description**

This API endpoint allows you to create a new tenant for a cloud-based service. Tenants are typically used in a multi-tenant system to provide isolated environments for different users or organizations.

**Request**

**Headers**

- **Content-Type:** application/json

**Parameters**

| Name      | Type    | Description                                          |
| --------- | ------- | ---------------------------------------------------- |
| `orderNo` | string  | Required. The order number associated with the tenant. |
| `domain`  | string  | Required. The desired domain name for the tenant. Must follow a specific regex pattern. |
| `userInfo` | integer | Optional. The ID of the user for which the tenant is being created. |

**Example Request**

```json
POST /create/tenant
Content-Type: application/json

{
    "orderNo": "12345",
    "domain": "example_tenant",
    "userInfo": 1
}
```

**Response**

Success Response

- **Status Code:** 200 OK
- **Data:**

```json
{
    "status": "success",
    "message": "Tenant created successfully."
}
```

Error Responses

- **Status Code:** 400 Bad Request
  - **Data:**

```json
{
    "status": "error",
    "message": "Invalid input data. Please check the request parameters."
}
```

- **Status Code:** 401 Unauthorized
  - **Data:**

```json
{
    "status": "error",
    "message": "Unauthorized. Please provide valid credentials."
}
```

- **Status Code:** 500 Internal Server Error
  - **Data:**

```json
{
    "status": "error",
    "message": "An internal server error occurred. Please try again later."
}
```

**Notes**

- This API is responsible for creating new tenants for a cloud-based service.
- The 'orderNo' and 'domain' parameters are required for the request.
- 'userInfo' is optional and can be used to specify the user for whom the tenant is being created.
- The 'domain' parameter must follow a specific regex pattern.
- Successful requests will return a status of "success" and a corresponding message.
- Error responses include various status codes and descriptive error messages.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish creating a cloud architecture we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90-Create-Tenant)

Creating a complete API documentation from a code snippet is a comprehensive task, and it typically involves providing information on endpoints, request parameters, response structures, authentication, and example requests and responses. Below, I'll provide a simplified outline for an API documentation based on the code you provided:

---


# 2. Change Domain API


The Change Domain API allows you to change the domain within a multi-tenant application. This API performs domain validation, interacts with a remote service, and handles responses accordingly.

**Base URL**

`https://api.example.com`

**Endpoint**

- **Change Domain**: `POST /change/domain`

**Request**

**Headers**

- `Content-Type`: `application/json`

**Request Parameters**

| Parameter      | Type   | Description                                            |
| -------------- | ------ | ------------------------------------------------------ |
| `currentDomain` | string | The current domain that needs to be changed.         |
| `newDomain`     | string | The new domain to replace the current domain.       |
| `lic_code`      | string | License code for the operation.                      |
| `product_id`    | integer | Product ID for the operation.                        |

**Example Request**

```json
POST /change/domain

{
  "currentDomain": "example-old.com",
  "newDomain": "example-new.com",
  "lic_code": "your_license_code",
  "product_id": 12345
}
```

**Response**

Success Response

- **HTTP Status Code**: 200 OK

```json
{
  "message": "Cloud domain changed successfully"
}
```

Error Responses

- **HTTP Status Code**: 400 Bad Request

```json
{
  "error": "Invalid domain format",
  "message": "The 'newDomain' parameter is not a valid domain."
}
```

- **HTTP Status Code**: 400 Bad Request

```json
{
  "error": "Domain not allowed",
  "message": "Changing to this domain is not allowed."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while changing the domain."
}
```

Authentication

This API requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

Error Handling

In case of an error, the API will return an error response with a corresponding HTTP status code and a JSON response object containing an error message.

Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

Notes

- The API communicates with a remote service to change the domain. The remote service is responsible for processing the request and returning a response.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish creating a cloud architecture we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90Change-Tenant-domain)

---


# 3. View Tenant

The `View Tenant` API allows you to retrieve a list of tenant data, subject to proper cloud configuration and authorization.

Base URL

`https://api.example.com`

Endpoint

- **View Tenant**: `GET /view/tenant`

Request

Headers

- `Authorization`: `Bearer YourAccessToken` (Authentication is required)

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "tenants": [
    {
      "id": 1,
      "name": "Tenant 1",
      "email": "tenant1@example.com"
    },
    {
      "id": 2,
      "name": "Tenant 2",
      "email": "tenant2@example.com"
    }
  ]
}
```

**Error Responses**

- **HTTP Status Code**: 401 Unauthorized

```json
{
  "error": "Unauthorized",
  "message": "You are not authorized to view tenant data."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while fetching tenant data."
}
```

Authentication

The `View Tenant` endpoint requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

Error Handling

In case of an error, the API returns structured error responses with corresponding HTTP status codes and JSON response objects containing error messages.

Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

Notes

- The `View Tenant` API retrieves tenant data, subject to proper cloud configuration and authorization.
- This API returns tenant data in a structured JSON format when accessed with valid authentication.
- Error responses are provided for unauthorized access and internal server errors.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish creating a cloud architecture we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90List-tenant-details)

---

Certainly, I'll provide you with an API documentation template for the "Get Tenants" endpoint based on the code you provided. This documentation outlines the details of this specific API endpoint:

---

# 4. Get Tenants
 
The `Get Tenants` API allows you to retrieve a list of tenants with various information such as order details, deletion dates, and more. Access to this endpoint is restricted to users with admin privileges.

Base URL

`https://api.example.com`

Endpoint

- **Get Tenants**: `GET /get-tenants`

Request

Headers

- `Authorization`: `Bearer YourAccessToken` (Authentication is required)

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "tenants": [
    {
      "id": 1,
      "name": "Tenant 1",
      "email": "tenant1@example.com",
      "order": {
        "order_id": 123,
        "order_number": "ORD-001"
      },
      "deletion_day": "2023-12-31",
      "domain": "example-tenant1.com",
      "database_name": "tenant1_db",
      "database_username": "tenant1_user"
    },
    {
      "id": 2,
      "name": "Tenant 2",
      "email": "tenant2@example.com",
      "order": {
        "order_id": 124,
        "order_number": "ORD-002"
      },
      "deletion_day": "2023-12-30",
      "domain": "example-tenant2.com",
      "database_name": "tenant2_db",
      "database_username": "tenant2_user"
    }
  ]
}
```

**Error Responses**

- **HTTP Status Code**: 401 Unauthorized

```json
{
  "error": "Unauthorized",
  "message": "You are not authorized to view tenant data."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while fetching tenant data."
}
```

Authentication

The `Get Tenants` endpoint requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

Error Handling

In case of an error, the API returns structured error responses with corresponding HTTP status codes and JSON response objects containing error messages.

Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

Notes

- The `Get Tenants` API retrieves tenant data, subject to proper authentication and admin privileges.
- This API returns tenant data in a structured JSON format, including information on tenants, their orders, deletion dates, domains, and database details.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish creating a cloud architecture we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90List-tenant-details) here some extra info is appeneded to the collection from agora itself like order, Deletion day etc..

---


# 5. Delete Tenant

The `Delete Tenant` API allows you to delete a tenant within your application. This endpoint performs tenant deletion, as well as additional cleanup and related actions.

Base URL

`https://api.example.com`

Endpoint

- **Delete Tenant**: `DELETE /delete-tenant`

Request

Headers

- `Authorization`: `Bearer YourAccessToken` (Authentication is required)

Request Parameters

| Parameter | Type   | Description                                |
| --------- | ------ | ------------------------------------------ |
| `id`      | string | The ID of the tenant to be deleted.        |
| `orderId` | string | (Optional) The ID of the associated order. |

**Example Request:**

```json
DELETE /delete-tenant?id=1&orderId=123
```

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "message": "Tenant deleted successfully."
}
```

**Error Responses**

- **HTTP Status Code**: 400 Bad Request

```json
{
  "error": "Bad Request",
  "message": "Invalid request. Please check your input data."
}
```

- **HTTP Status Code**: 401 Unauthorized

```json
{
  "error": "Unauthorized",
  "message": "You are not authorized to delete tenants."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while deleting the tenant."
}
```

Authentication

The `Delete Tenant` endpoint requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

Error Handling

In case of an error, the API returns structured error responses with corresponding HTTP status codes and JSON response objects containing error messages.

Notes

- The `Delete Tenant` API performs tenant deletion and related cleanup actions, such as deleting associated cron jobs and records.
- This API returns a success message upon successful tenant deletion and provides error messages for various error scenarios.
- It supports an optional `orderId` parameter for deleting associated orders.
- Proper authentication and authorization are required to access this endpoint.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish deleting a cloud tenant we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90-Delete-Cloud)

---


# 6. Delete Cloud Instance for Client

The `Delete Cloud Instance for Client` API allows you to delete a cloud instance for a client based on an order number and a flag indicating whether the deletion should be performed.

Base URL

`https://api.example.com`

Endpoint

- **Delete Cloud Instance for Client**: `GET /delete/domain/{orderNumber}/{isDelete}`

Request Parameters

| Parameter    | Type   | Description                                      |
| ------------ | ------ | ------------------------------------------------ |
| `orderNumber` | string | The order number associated with the cloud instance to be deleted. |
| `isDelete`     | boolean | A boolean flag (0 or 1) indicating whether to perform the deletion. |

**Example Request:**

```json
GET /delete/domain/ORD-001/1
```

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "message": "Cloud instance successfully deleted."
}
```

**Error Responses**

- **HTTP Status Code**: 400 Bad Request

```json
{
  "error": "Bad Request",
  "message": "Invalid request. Please check your input data."
}
```

- **HTTP Status Code**: 401 Unauthorized

```json
{
  "error": "Unauthorized",
  "message": "You are not authorized to delete the cloud instance."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while deleting the cloud instance."
}
```

Authentication

The `Delete Cloud Instance for Client` API requires proper authentication. The user making the request must be authenticated and authorized to perform this action.

Response Format

The response format is JSON, containing a message to indicate the result of the deletion or an error message if something goes wrong.

Notes

- The `Delete Cloud Instance for Client` API deletes a cloud instance based on an order number and a deletion flag.
- Proper authentication and authorization are required to access this endpoint.
- The API performs various checks and actions, such as deleting associated records, cron jobs, and licenses, based on the provided order number and deletion flag.
- This is the final response now an API is called within the code also which for the cloud architecture if you finish deleting a cloud tenant we would suggest following this API structure for the API that will be present on the cloud [Check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90-Delete-Cloud)
- This deletes order of the client as well

---


# 7. Enable Cloud

The `Enable Cloud` API allows you to enable or disable cloud functionality within your application. This API updates a configuration setting that controls the availability of cloud functionality.

Base URL

`https://api.example.com`

Endpoint

- **Enable Cloud**: `POST /enable/cloud`

Request Parameters

| Parameter | Type   | Description                                      |
| --------- | ------ | ------------------------------------------ |
| `debug`   | boolean | A boolean flag indicating whether to enable (true) or disable (false) cloud functionality. |

**Example Request:**

```json
POST /enable/cloud
{
  "debug": true
}
```

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "message": "Cloud functionality updated successfully."
}
```

**Error Responses**

- **HTTP Status Code**: 400 Bad Request

```json
{
  "error": "Bad Request",
  "message": "Invalid request. Please check your input data."
}
```

- **HTTP Status Code**: 500 Internal Server Error

```json
{
  "error": "Server Error",
  "message": "An internal server error occurred while updating cloud functionality."
}
```

Authentication

The `Enable Cloud` API may require proper authentication based on your application's requirements. The user making the request should have the necessary privileges to update cloud functionality.

Response Format

The response format is JSON, containing a message to indicate the result of the cloud functionality update or an error message if something goes wrong.

Notes

- The `Enable Cloud` API updates a configuration setting to enable or disable cloud functionality based on the provided `debug` flag.
- Proper authentication and authorization may be required to access this endpoint.
- The API returns a success message upon successfully updating cloud functionality and provides error messages for various error scenarios.

---


# 8. Domain Cloud Autofill

The `Domain Cloud Autofill` API provides a domain value for cloud services based on the user's company name. It generates a modified company name that can be used as part of a domain.

Base URL

`https://api.example.com`

Endpoint

- **Domain Cloud Autofill**: `GET /api/domain`

Request Parameters

This API does not require specific request parameters. It automatically generates a domain value based on the user's company name.

**Example Request:**

```json
GET /api/domain
```

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "data": "modifiedcompanyname"
}
```

Authentication

The `Domain Cloud Autofill` API may require proper authentication based on your application's requirements. Ensure that the user making the request is authenticated.

Response Format

The response format is JSON, containing a modified company name that can be used as part of a domain.

Notes

- The `Domain Cloud Autofill` API generates a domain value based on the user's company name.
- It removes spaces from the company name and converts uppercase letters to lowercase.
- The modified company name is returned as a response in JSON format.

---


# 9. Order Domain Cloud Autofill

The `Order Domain Cloud Autofill` API provides a domain value for cloud services based on the provided order ID. It retrieves the modified domain value associated with the specified order.

Base URL

`https://api.example.com`

Endpoint

- **Order Domain Cloud Autofill**: `POST /api/takeCloudDomain`

Request Parameters

| Parameter  | Type   | Description                                      |
| ---------- | ------ | ------------------------------------------ |
| `orderId` | string | The order ID for which the modified domain value is requested. |

**Example Request:**

```json
POST /api/takeCloudDomain
{
  "orderId": "ORD-001"
}
```

Response

**Success Response**

- **HTTP Status Code**: 200 OK

```json
{
  "data": "modifieddomainvalue"
}
```

**Error Response**

- **HTTP Status Code**: 200 OK

```json
{
  "data": ""
}
```

Authentication

The `Order Domain Cloud Autofill` API may require proper authentication based on your application's requirements. Ensure that the user making the request is authenticated.

Response Format

The response format is JSON, containing the modified domain value associated with the specified order. If no value is found, an empty string is returned.

Notes

- The `Order Domain Cloud Autofill` API retrieves the modified domain value associated with the specified order ID.
- It returns the modified domain value as a response in JSON format.
- If no value is found, an empty string is returned in the response.

---


# 10. Upgrade Cost Calculator API Documentation

This API allows you to calculate the cost of upgrading a service plan based on the number of agents and other parameters.

Authentication

This API does not require authentication.

Base URL

- Base URL: `https://yourapi.com`

Calculate Upgrade Cost

Calculate the cost of upgrading a service plan.

- **URL:** `/get-cloud-upgrade-cost`
- **Method:** POST

Request

- **Headers:** None required.

- **Request Body:**

| Request Parameter | Type     | Description                                  |
|-------------------|----------|----------------------------------------------|
| plan              | integer  | The ID of the new service plan.             |
| agents            | integer  | The number of agents for the new plan.     |
| orderId           | integer  | The order ID associated with the subscription.|

Example Request

```http
POST /get-cloud-upgrade-cost
Content-Type: application/json

{
  "plan": 2,
  "agents": 10,
  "orderId": 123
}
```

Response

Success Response (200 OK)

The API will respond with a JSON object containing the following fields:

- `priceoldplan` (string): The price for the old plan in the specified currency.
- `pricenewplan` (string): The price for the new plan in the specified currency.
- `price_to_be_paid` (string): The calculated price to be paid for the upgrade in the specified currency.
- `discount` (string): Any applicable discount in the specified currency.
- `priceperagent` (string): The price per agent in the specified currency.

Example Response (200 OK)

```json
{
  "priceoldplan": "$300.00",
  "pricenewplan": "$500.00",
  "price_to_be_paid": "$200.00",
  "discount": "$0.00",
  "priceperagent": "$50.00"
}
```

In this response, all monetary values are presented in the specified currency and formatted using the `currencyFormat` function with `true` to indicate that it includes a currency symbol.

```

Error Response (500 Internal Server Error)

- **Price To Be Paid** (string): 'NaN'
- **Discount** (string): 'NaN'
- **Currency** (string): 'NaN'

Example Error Response (500 Internal Server Error)

```json
{
  "price_to_be_paid": "NaN",
  "discount": "NaN",
  "currency": "NaN"
}
```

Error Handling

- Common error codes: The API follows HTTP status codes for error handling.
- Error response format: JSON format with error details.
- Example error responses are provided in the response section.

---


# 11. Agent Alteration API Documentation

This API allows you to perform agent-related alterations in the cloud service.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Agent Alteration

Perform agent-related alterations in the cloud service.

- **URL:** `/changeAgents`
- **Method:** POST

Request

- **Headers:** Authentication headers may be required.

- **Request Body:**

| Request Parameter | Type     | Description                                  |
|-------------------|----------|----------------------------------------------|
| newAgents         | integer  | The number of new agents for the alteration.|
| orderId           | integer  | The order ID associated with the subscription.|
| product_id        | integer  | The product ID associated with the subscription.|
| Other parameters  | Varies   | Other required parameters for the specific action.|

Example Request

```http
POST /changeAgents
Content-Type: application/json

{
  "newAgents": 10,
  "orderId": 123,
  "product_id": 456
}
```

Response

Success Response (200 OK)

- Describe the response format and the data returned upon successful agent alteration.

Example Response (200 OK)

```json
{
  "invoice_url": "https://yourapi.com/paynow/789"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```
Note:
- After the payment for the agent is complete an event is fired to trigger to do the changes on the cloud and the API format that we follow on the cloud is [check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90-Change-number-of-agents)
----


# 12. Upgrade/Downgrade Cloud Service API Documentation

This API allows you to initiate an upgrade or downgrade of a cloud service plan, providing details about the payment calculations.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Upgrade/Downgrade Cloud Service

Initiate an upgrade or downgrade of a cloud service plan.

- **URL:** `/upgradeDowngradeCloud`
- **Method:** POST

Request

- **Headers:** Authentication headers may be required.

- **Request Parameters:**

| Request Parameter | Type     | Description                                  |
|-------------------|----------|----------------------------------------------|
| id                | integer  | The ID of the new service plan.             |
| agents            | integer  | The number of agents for the new plan.     |
| orderId           | integer  | The order ID associated with the subscription.|

Example Request

```http
POST /upgradeDowngradeCloud?id=3&agents=15&orderId=123
Content-Type: application/json
```

Response

Success Response (200 OK)

- Describe the response format and the data returned upon a successful upgrade/downgrade initiation.

Example Response (200 OK)

```json
{
  "redirectTo": "https://yourapi.com/checkout"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```
Note:
- After the payment for the upgrade or downgrade of plan is complete an event is fired to triggerthe changes on the cloud and the API format that we follow on the cloud is [check this format](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-Architecture%E2%80%90Change-plan)
---


# 13. Currency Formatting API Documentation

This API allows you to format a given amount in the specified currency.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Format Currency

Format a given amount in the specified currency.

- **URL:** `/format-currency`
- **Method:** POST

Request

- **Headers:** Authentication headers may be required.

- **Request Body:**

| Request Parameter | Type     | Description                                  |
|-------------------|----------|----------------------------------------------|
| amount            | float    | The numeric value to be formatted.          |
| currency          | string   | The currency code or symbol for formatting.|

Example Request

```http
POST /format-currency
Content-Type: application/json

{
  "amount": 100.00,
  "currency": "USD"
}
```

Response

Success Response (200 OK)

- Describe the response format and the formatted value of the amount.

Example Response (200 OK)

```json
{
  "formatted_value": "$100.00"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```
---


# 14. Currency Format Processing API Documentation

This API allows you to format a total price using the user's country-specific currency.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Process Format

Format a total price using the user's country-specific currency.

- **URL:** `/processFormat`
- **Method:** POST

Request

| Headers         | Content-Type: application/json |
| --------------- | ----------------------------- |
| Request Body    |                            |
| - `totalPrice`  | (float, required)            |

Example Request

```https
POST /processFormat
Content-Type: application/json

{
  "totalPrice": 100.00
}
```

Response

Success Response (200 OK)

- Describe the response format and the formatted total price.

Example Response (200 OK)

```json
{
  "formatted_total_price": "₹100.00"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```

---

# 15. Payment Calculation API Documentation

This API allows you to calculate and display payment information for the specified number of agents.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Calculate and Display Payment Information

Calculate and display payment information for the specified number of agents.

- **URL:** `/get-agent-inc-dec-cost`
- **Method:** POST

Request

| Headers         | Authentication headers may be required. |
| --------------- | --------------------------------------- |
| Request Body    |                            |
| - `number`      | (integer, required)            |
| - `oldAgents`   | (integer, required)            |
| - `orderId`     | (integer, required)            |

Example Request

```https
POST /get-agent-inc-dec-cost
Content-Type: application/json

{
  "number": 10,
  "oldAgents": 5,
  "orderId": 123
}
```

Response

Success Response (200 OK)

- Describe the response format and the calculated payment details.

Example Response (200 OK)

```json
{
  "pricePerAgent": "$50.00",
  "totalPrice": "$500.00",
  "priceToPay": "$200.00"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```

---

# 16. Update User Session API Documentation

This API allows users to update their session settings.

Authentication

This API may require authentication and authorization. Please refer to the authentication documentation for details.

Base URL

- Base URL: `https://yourapi.com`

Update User Session

Update the user's session settings.

- **URL:** `/update-session`
- **Method:** POST

Request

| Headers         | Authentication headers may be required. |
| --------------- | --------------------------------------- |
| Request Body    |                            |
| - `isChecked`   | (boolean, optional)            |

Example Request

```https
POST /update-session
Content-Type: application/json

{
  "isChecked": true
}
```

Response

Success Response (200 OK)

- Describe the response format and the success message.

Example Response (200 OK)

```json
{
  "message": "Your a developer that's why you're checking this"
}
```

Error Response (4xx or 5xx)

- Describe the possible error responses and their meanings.

Example Error Response (400 Bad Request)

```json
{
  "error": "Invalid input data. Please check the request parameters."
}
```

---

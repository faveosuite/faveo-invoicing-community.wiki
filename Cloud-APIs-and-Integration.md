# Tenant Creation API

## Endpoint

- **URL:** `/create/tenant`
- **Method:** POST

## Description

This API endpoint allows you to create a new tenant for a cloud-based service. Tenants are typically used in a multi-tenant system to provide isolated environments for different users or organizations.

## Request

### Headers

- **Content-Type:** application/json

### Parameters

| Name      | Type    | Description                                          |
| --------- | ------- | ---------------------------------------------------- |
| `orderNo` | string  | Required. The order number associated with the tenant. |
| `domain`  | string  | Required. The desired domain name for the tenant. Must follow a specific regex pattern. |
| `userInfo` | integer | Optional. The ID of the user for which the tenant is being created. |

### Example Request

```json
POST /create/tenant
Content-Type: application/json

{
    "orderNo": "12345",
    "domain": "example_tenant",
    "userInfo": 1
}
```

## Response

### Success Response

- **Status Code:** 200 OK
- **Data:**

```json
{
    "status": "success",
    "message": "Tenant created successfully."
}
```

### Error Responses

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

## Notes

- This API is responsible for creating new tenants for a cloud-based service.
- The 'orderNo' and 'domain' parameters are required for the request.
- 'userInfo' is optional and can be used to specify the user for whom the tenant is being created.
- The 'domain' parameter must follow a specific regex pattern.
- Successful requests will return a status of "success" and a corresponding message.
- Error responses include various status codes and descriptive error messages.

Creating a complete API documentation from a code snippet is a comprehensive task, and it typically involves providing information on endpoints, request parameters, response structures, authentication, and example requests and responses. Below, I'll provide a simplified outline for an API documentation based on the code you provided:

---


# Change Domain API


The Change Domain API allows you to change the domain within a multi-tenant application. This API performs domain validation, interacts with a remote service, and handles responses accordingly.

## Base URL

`https://api.example.com`

## Endpoint

- **Change Domain**: `POST /change/domain`

## Request

### Headers

- `Content-Type`: `application/json`

### Request Parameters

| Parameter      | Type   | Description                                            |
| -------------- | ------ | ------------------------------------------------------ |
| `currentDomain` | string | The current domain that needs to be changed.         |
| `newDomain`     | string | The new domain to replace the current domain.       |
| `lic_code`      | string | License code for the operation.                      |
| `product_id`    | integer | Product ID for the operation.                        |

### Example Request

```json
POST /change/domain

{
  "currentDomain": "example-old.com",
  "newDomain": "example-new.com",
  "lic_code": "your_license_code",
  "product_id": 12345
}
```

## Response

### Success Response

- **HTTP Status Code**: 200 OK

```json
{
  "message": "Cloud domain changed successfully"
}
```

### Error Responses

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

## Authentication

This API requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

### Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

## Error Handling

In case of an error, the API will return an error response with a corresponding HTTP status code and a JSON response object containing an error message.

## Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

## Notes

- The API communicates with a remote service to change the domain. The remote service is responsible for processing the request and returning a response.

---
Certainly, here's the API documentation specifically for the `View Tenant` endpoint:

---

#View Tenant

The `View Tenant` API allows you to retrieve a list of tenant data, subject to proper cloud configuration and authorization.

## Base URL

`https://api.example.com`

## Endpoint

- **View Tenant**: `GET /view/tenant`

## Request

### Headers

- `Authorization`: `Bearer YourAccessToken` (Authentication is required)

### Response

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

### Authentication

The `View Tenant` endpoint requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

#### Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

## Error Handling

In case of an error, the API returns structured error responses with corresponding HTTP status codes and JSON response objects containing error messages.

## Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

## Notes

- The `View Tenant` API retrieves tenant data, subject to proper cloud configuration and authorization.
- This API returns tenant data in a structured JSON format when accessed with valid authentication.
- Error responses are provided for unauthorized access and internal server errors.

---

Certainly, I'll provide you with an API documentation template for the "Get Tenants" endpoint based on the code you provided. This documentation outlines the details of this specific API endpoint:

---

# Get Tenants
 
The `Get Tenants` API allows you to retrieve a list of tenants with various information such as order details, deletion dates, and more. Access to this endpoint is restricted to users with admin privileges.

## Base URL

`https://api.example.com`

## Endpoint

- **Get Tenants**: `GET /get-tenants`

## Request

### Headers

- `Authorization`: `Bearer YourAccessToken` (Authentication is required)

### Response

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

### Authentication

The `Get Tenants` endpoint requires authentication using API keys or tokens. Ensure you include the authentication credentials in the request headers.

#### Example Authentication Header

- `Authorization`: `Bearer YourAccessToken`

## Error Handling

In case of an error, the API returns structured error responses with corresponding HTTP status codes and JSON response objects containing error messages.

## Rate Limiting

This API has rate limiting in place. Ensure you stay within the defined rate limits to avoid being temporarily blocked from making requests.

## Notes

- The `Get Tenants` API retrieves tenant data, subject to proper authentication and admin privileges.
- This API returns tenant data in a structured JSON format, including information on tenants, their orders, deletion dates, domains, and database details.

---

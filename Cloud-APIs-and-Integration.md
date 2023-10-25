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

Please note that this is a basic API documentation template. In a real-world scenario, you should include more detailed information, request and response examples, and potentially security and authentication details based on your application's requirements. Additionally, you may want to specify the expected format of the response and any specific error codes relevant to your application.
**Login Api's**

### 1. Login

- **Endpoint**: `/login`
- **Method**: `POST`
- **Description**: Checks the user's login credentials and authenticates them into the system.

#### Request Parameters

| Parameter Name          | Type    | Required | Description                              |
| ------------------------ | ------- | -------- | ---------------------------------------- |
| `_token`                 | string  | required | CSRF token for form submission security. |
| `email_username`         | string  | required | User's email address or username.        |
| `password1`              | string  | required | User's account password.                 |
| `login`                  | array   | optional | HoneyPot Field for recognize bots |
| `g-recaptcha-response`   | string  | required | Google reCAPTCHA validation token.       |

#### Sample Request

```http
POST /login
Content-Type: application/json

{
  "_token": "exampleCsrfToken123",
  "email_username": "user@example.com",
  "password1": "Example@123",
  "login": {
    "abc123xyz": "",
    "def456uvw": "encryptedValueHere"
  },
  "g-recaptcha-response": "exampleRecaptchaTokenXYZ"
}
```

### Sample Response
```json
{
  "success": true,
  "message": "LoggedIn"
}

{
  "success": true,
  "message": "Unverified User"
  "data":UserDetails
}
{
  "success": true,
  "message": "verify-2fa"
}
```
**Login Api's**

### 1. Check Login Credentials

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

### 2. Login Page Data

- **Endpoint**: `/login`
- **Method**: `GET`
- **Description**: Fetches the login page configuration, including reCAPTCHA, API keys, and third-party login status.

#### Request Parameters

| Parameter Name | Type | Required | Description |
| --------------- | ---- | -------- | ------------ |
| *(none)* | — | — | This endpoint does not require any parameters. |

#### Sample Request

```http
GET /login
Content-Type: application/json
```
#### Sample Response

```json
{
  "success": true,
  "message": "LoginPage",
  "data": {
    "status": {
      "recaptcha_status": 1,
      "v3_recaptcha_status": 0,
      "msg91_status": 0,
      "emailverification_status": 1,
      "terms": 1
    },
    "apiKeys": {
      "nocaptcha_sitekey": "6LfnukwrAAAAANytUipCNTbtsdQSGgRDRVJ-cB4M",
      "captcha_secretCheck": "6LfnukwrAAAAANS9fKBp-niE0TGlF7czdyJ7xg2t",
      "msg91_auth_key": "54870AUWW1iZ9Ze5e5689daP1",
      "terms_url": "https://faveohelpdesk.com"
    },
    "analyticsTag": "G-6G5FXVGRYN",
    "location": {},
    "google_status": 0,
    "github_status": 0,
    "twitter_status": 0,
    "linkedin_status": 0,
   "country":"IN",
  }
}
```
### 3. Get Countries

- **Endpoint**: `/get-countries`
- **Method**: `GET`
- **Description**: Retrieves a list of countries with their respective ISO country codes.

#### Request Parameters

| Parameter Name | Type | Required | Description |
| --------------- | ---- | -------- | ------------ |
| *(none)* | — | — | This endpoint does not require any parameters. |

#### Sample Request

```http
GET /get-countries
Content-Type: application/json
```

#### Sample Response

```json
{
{
  "success": true,
  "message": "countries",
  "data": {
    "AF": "Afghanistan",
    "AL": "Albania",
    "DZ": "Algeria",
    "AS": "American Samoa",
    "AD": "Andorra",
    "AO": "Angola",
    "AI": "Anguilla",
    "AG": "Antigua and Barbuda",
    "AR": "Argentina",
    "AM": "Armenia"
  }
}
}
```

### 3. Register User

- **Endpoint**: `auth/register`
- **Method**: `POST`
- **Description**: Registers a new user by collecting personal details, contact information, password, and verifying reCAPTCHA.

#### Request Parameters

| Parameter Name          | Type    | Required | Description |
| ------------------------ | ------- | -------- | ----------- |
| `first_name`            | string  | required | User's first name |
| `last_name`             | string  | required | User's last name |
| `email`                 | string  | required | User's email address |
| `company`               | string  | optional | Company or organization name |
| `address`               | string  | required | User's address |
| `country`               | string  | required | ISO country code (e.g., `IN`) |
| `mobile`                | string  | required | User's mobile number |
| `mobile_code`           | string  | required | Country calling code (e.g., `91`) |
| `mobile_country_iso`    | string  | required | ISO mobile country code |
| `state`                 | string  | required | ISO state code (e.g., `IN-KA`) |
| `password`              | string  | required | User's password |
| `password_confirmation` | string  | required | Must match password |
| `g-recaptcha-response`  | string  | required | Google reCAPTCHA token |
| `registerForm`          | array   | optional | Internal encrypted form/session tokens |
| `terms`                 | string  | required | `"true"` if terms are accepted |
| `register`              | string  | optional | Internal field |

#### Sample Request

```http
POST auth/register
Content-Type: application/json

{
  "first_name": "John",
  "last_name": "Doe",
  "email": "john@example.com",
  "company": "Example Corp",
  "address": "123 Main Street",
  "country": "US",
  "mobile": "9876543210",
  "mobile_code": "1",
  "mobile_country_iso": "US",
  "state": "US-CA",
  "password": "Example@123",
  "password_confirmation": "Example@123",
  "g-recaptcha-response": "exampleRecaptchaTokenXYZ",
  "registerForm": {
    "abc123xyz": "",
    "def456uvw": "encryptedValueHere"
  },
  "terms": "true",
  "register": ""
}
```

#### Sample Response
```json
{
  "success": true,
  "message": "Registered Successfully"
}
```
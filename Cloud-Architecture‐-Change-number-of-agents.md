### Perform Agent Upgrade or Downgrade

- **Endpoint**: `/performAgentUpgradeOrDowngrade`
- **Method**: `POST`
- **Description**: Perform agent count

 upgrade or downgrade for a tenant.

#### Request Parameters

| Parameter Name | Type   | Required | Description                          |
| -------------- | ------ | -------- | ------------------------------------ |
| `app_key`      | string | required | Your secret key.                     |
| `installation_path` | string | required | The installation path of the tenant. |
| `licenseCode` | string | required | The new license code.                 |
| `old_lic_code` | string | required | The old license code.                 |

#### Sample Request

```http
POST /performAgentUpgradeOrDowngrade
Content-Type: application/json

{
  "app_key": "YOUR_THIRD_PARTY_APP_KEY",
  "installation_path": "tenant-installation-path",
  "licenseCode": "new-license-code",
  "old_lic_code": "old-license-code"
}
```

#### Sample Response

```json
{
  "status": "success",
  "message": "Your agent count has been changed"
}
```

We suggest following this format while sending data to your cloud as well as returning a response from your cloud
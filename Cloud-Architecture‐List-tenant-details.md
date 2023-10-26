### List Tenants

- **Endpoint**: `/tenants`
- **Method**: `GET`
- **Description**: Retrieve a list of all tenants.

#### Request Parameters

| Parameter Name | Type   | Required | Description                  |
| -------------- | ------ | -------- | ---------------------------- |
| `app_key`      | string | required | Your secret key.             |

#### Sample Request

```http
GET /tenants?app_key=YOUR_THIRD_PARTY_APP_KEY
```

#### Sample Response

```json
{
  "status": "success",
  "message": [
    {
      "id": "tenant-id-1",
      "domain": "tenant-domain-1",
      "database_name": "tenant-database-1",
      "database_user_name": "tenant-username-1"
    },
    {
      "id": "tenant-id-2",
      "domain": "tenant-domain-2",
      "database_name": "tenant-database-2",
      "database_user_name": "tenant-username-2"
    }
  ]
}
```

Note: The request data you see is the data Agora invoicing will be sending and will be expecting the response from your cloud in the format which is mentioned here and then the parent API [Get Tenants](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-APIs-and-Integration#3-view-tenant) and [view Tenant](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-APIs-and-Integration#3-view-tenant) will continue executing
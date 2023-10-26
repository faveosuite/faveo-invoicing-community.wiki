### Delete Tenant

- **Endpoint**: `/tenants`
- **Method**: `DELETE`
- **Description**: Delete a tenant.

#### Request Parameters

| Parameter Name | Type   | Required | Description               |
| -------------- | ------ | -------- | ------------------------- |
| `app_key`      | string | required | Your secret key.          |
| `id`           | string | required | The ID of the tenant to be deleted. |


#### Sample Request

```http
DELETE /tenants
Content-Type: application/json

{
  "app_key": "YOUR_THIRD_PARTY_APP_KEY",
  "id": "tenant-to-delete-id"
}
```

#### Sample Response

```json
{
  "status": "success",
  "message": "Tenant deleted successfully"
}
```

Note: The request data you see is the data Agora invoicing will be sending and will be expecting the response from your cloud in the format which is mentioned here and then the parent API [Delete tenant](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-APIs-and-Integration#5-delete-tenant) and [Delete tenant by client](https://github.com/ladybirdweb/agora-invoicing-community/wiki/Cloud-APIs-and-Integration#5-delete-tenant) will continue executing
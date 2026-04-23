## Set Directory Path

**URL:** `/api/admin/setPath`

**Method:** `POST`

**Description:** Sets the directory path.

### Parameters

| Parameter | Type   | Required/Optional | Description                                  |
|-----------|--------|-------------------|----------------------------------------------|
| `archives_path` | String | Required | The path to the archives directory. |
| `query_path` | String | Required | The path to the queries directory. |

### Response

```json
{ 
    "message" : "The path is set",
}
```
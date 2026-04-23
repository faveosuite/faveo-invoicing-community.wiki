## Get Exception Logs

**URL:** `/api/admin/logs/exception`

**Method:** `GET`

**Description:** Retrieves the exception logs.

### Parameters

This endpoint does not require any parameters.

### Response

```json
{
    "success": true,
    "message": "",
    "data":  [
            {
                "id": 598,
                "log_category_id": 1,
                "file": "\/var\/www\/html\/manager\/vendor\/laravel\/framework\/src\/Illuminate\/Filesystem\/Filesystem.php",
                "line": 205,
                "trace": "Error",
                "created_at": "2024-09-10T04:52:52.000000Z",
                "updated_at": "2024-09-10T04:52:52.000000Z",
                "name": "default",
                "category": {
                    "id": 1,
                    "name": "default"
                }
            },
            {
                "id": 597,
                "log_category_id": 1,
                "file":  "Error",
                "created_at": "2024-09-09T10:12:10.000000Z",
                "updated_at": "2024-09-09T10:12:10.000000Z",
                "name": "default",
                "category": {
                    "id": 1,
                    "name": "default"
                }
            },
    ]
}
```


## Dashboard

**URL:** `/api/admin/dashboarddropdown`

**Method:** `GET`

**Description:** Retrieve the dashboard analytics.

### Parameters

This endpoint does not require any parameters.

### Response

```json
{
    "success": true,
    "message": "All license manager analytics are displayed here",
    "data": {
        "productsCount": 22,
        "versionsCount": 30,
        "licenseCount": 872,
        "installationsCount": 784,
        "callbacksCount": 8726,
        "latestProducts": [
            {
                "product_id": 242,
                "product_title": "Test Product",
                "product_description": "",
                "product_sku": "ersys45ys",
                "product_url_homepage": "",
                "product_url_download": "",
                "product_date": "2024-08-19",
                "product_version": "",
                "product_envato_id": null,
                "product_status": 1,
                "created_at": null,
                "updated_at": null,
                "deleted_at": null,
                "licenses_count": 0,
                "installations_count": 0,
                "versions": null,
                "versions_count": 0
            },
        ],
         "latestVersions": [
            {
                "version_id": 63523,
                "product_id": 256,
                "version_number": "v3.0.1",
                "version_install_file": "",
                "version_install_query": "",
                "version_raw_install_query": "",
                "version_upgrade_file": "",
                "version_upgrade_query": "",
                "version_raw_upgrade_query": "",
                "version_install_limit": 0,
                "version_install_count": 0,
                "version_upgrade_limit": 0,
                "version_upgrade_count": 0,
                "version_changelog": "",
                "version_date": "2024-08-21",
                "version_expire_date": "2024-08-21",
                "version_comments": "",
                "version_status": 1,
                "expired": 1,
                "created_at": null,
                "updated_at": null,
                "product": [
                    {
                        "product_id": 256,
                        "product_title": "Product"
                    }
                ]
            },
         ],
          "latestInstallations": [
            {
                "installation_id": 15626,
                "product_id": 81,
                "client_id": null,
                "license_code": "UYASDVARKXQ0000",
                "installation_ip": "127.0.0.2",
                "installation_domain": "admin.demo\/manager\/public\/api\/",
                "installation_disable_ip_verification": 0,
                "installation_date": "2024-09-08",
                "installation_status": 1,
                "installation_hash": "14e9bac1hshbadjbjje49fc9e132eaa6f761ee9b71b0f953d04ca3cad06c6c",
                "created_at": null,
                "updated_at": null,
                "license": {
                    "license_id": 15915,
                    "license_code": "UYASDVARKXQ0000"
                }
            },
          ],
          "latestCallbacks": [
            {
                "callback_id": 112490,
                "product_id": 17,
                "client_id": null,
                "license_code": "CYVGJTFIYEFR0000",
                "callback_ip": "127.0.0.1",
                "callback_domain": "demo.admin\/manager\/public",
                "callback_date_time": "2024-09-09 05:38:52",
                "callback_status": 1,
                "created_at": null,
                "updated_at": null
            },
          ],
          "latestReports": [
            {
                "report_id": 119498,
                "product_id": 0,
                "account_id": 1,
                "license_code": null,
                "report_date_time": "2024-09-10 06:01:54",
                "report_text": "new productconfiguration file generated.",
                "report_system": 1,
                "report_status": 1,
                "created_at": null,
                "updated_at": null,
                "license": null
            },
          ],
          "expiredVersions": [
            {
                "version_id": 462,
                "product_id": 8,
                "version_number": "v4.1.0",
                "version_install_file": "",
                "version_install_query": "",
                "version_raw_install_query": "",
                "version_upgrade_file": "Product-v4.1.0_ba83ac86cshbdhbkhs7d768fb3ade.zip",
                "version_upgrade_query": "",
                "version_raw_upgrade_query": "",
                "version_install_limit": 0,
                "version_install_count": 0,
                "version_upgrade_limit": 0,
                "version_upgrade_count": 4,
                "version_changelog": "",
                "version_date": "2020-10-07",
                "version_expire_date": "0000-00-00",
                "version_comments": "",
                "version_status": 1,
                "expired": 1,
                "created_at": null,
                "updated_at": null
            },
          ],
          "latestClients": [
            {
                "client_id": 12,
                "client_email": "client05sep@gmail.com",
                "client_active_date": "2024-09-05",
                "client_status": 1,
                "license_count": 2,
                "full_name": "demo admin"
            },
          ],
          "latestLicenses": [
            {
                "license_id": 18980,
                "client_id": null,
                "product_id": 218,
                "license_code": "VGUTVTCNPXHDTI",
                "license_date": "2024-08-06",
                "license_status": 1,
                "client_email_or_license_code": "VGUTVTCNPXHDTI",
                "product": {
                    "product_id": 218,
                    "product_title": "Product"
                },
                "clients": null
            },
          ],
          "expiringSupport": [
            {
                "license_id": 15492,
                "client_id": null,
                "product_id": 47,
                "license_code": "VGUTVTCNPXHDTI",
                "license_date": "2023-09-12",
                "license_support_date": "2024-09-11",
                "license_status": 1,
                "product": {
                    "product_id": 47,
                    "product_title": "Product Pro"
                },
                "clients": null
            },
          ],
           "expiringUpdates": [
            {
                "license_id": 15492,
                "client_id": null,
                "product_id": 47,
                "license_code": "YFVJVHJWDPA0010",
                "license_date": "2023-09-12",
                "license_updates_date": "2024-09-11",
                "license_status": 1,
                "product": {
                    "product_id": 47,
                    "product_title": "Test Product Pro"
                },
                "clients": null
            },
           ],
    }
}

```


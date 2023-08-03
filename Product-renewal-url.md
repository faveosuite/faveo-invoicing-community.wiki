 ### Description:<br/>
Get product renewal URL
<br/>

### URL: <br/>
api/v1/renewurl

<br/>

### Parameters:

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Name</b></th>
    <th class="tg-yw4l"><b>Data Type</b></th>
    <th class="tg-yw4l"><b>Required / Optional</b></th>
   <th class="tg-yw4l"><b>Description</b></th>

  </tr>
  <tr>
    <td class="tg-yw4l">domain</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Name Of Your Domain</td>

  </tr>

</table>



### HTTP Method:<br/>
 POST
### Response Format:<br/>
 JSON
### Response:
Return result success/fails
### JSON Response Example:
**Error Response:**
{"error":"Attempt to read property \"order_id\" on null"}
<br/>
**Validation Failed Response:**
{
    "error": {
        "domain": [
            "The domain field is required."
        ]
    }
}
<br/>
**Success** : Renewal url
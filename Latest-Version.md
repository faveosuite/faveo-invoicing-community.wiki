 ### Description:<br/>
Get latest version of your product
<br/>

### URL: <br/>
api/v1/version/latest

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
    <td class="tg-yw4l">Title</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Name Of Your Product</td>

  </tr>

</table>



### HTTP Method:<br/>
 GET
### Response Format:<br/>
 JSON
### Response:
Return result success/fails

### JSON Response Example:
**Success Response :**
{
    "version": "1.9.18"
}<br/>
**Validation Failed Response:**
{
    "error": {
        "title": [
            "The title field is required."
        ]
    }
}
<br/>
**Error Response:**
 {
  "error": "message"
}

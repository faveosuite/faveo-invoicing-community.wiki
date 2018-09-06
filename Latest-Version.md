 ### Description:<br/>
Get latest version of your product
<br/>

### URL: <br/>
https://www.faveohelpdesk.com/billing/public/version/latest

<br/>
### Parameters:


<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Required/Optional</b></th>
   <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">url</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Name of your product</td>
  </tr>

</table>


### HTTP Method:<br/>
 GET
### Response Format:<br/>
 JSON
### Response:
Return result success/fails

### JSON Response Example:
### Success Response :
{
   "version": "1.9.18"

}

### Validattion Fail Response:
 {
  "error": "Undefined variable: s"
}{
    "error": {
        "title": [
            "The title field is required."
        ]
    }
}
### Error Response:
 {
  "error": "message"
}


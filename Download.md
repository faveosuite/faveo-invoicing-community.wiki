 ### Description:<br/>
Download the application file from agora billing
<br />
### URL: <br/>
api/v1/download/product

<br/>
 Paramaters:
<br/>

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Name</b></th>
    <th class="tg-yw4l"><b>Datatype</b></th>
    <th class="tg-yw4l"><b>Required/Optional</b></th>
   <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
<td class="tg-yw4l">Domain</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Optional</td>
<td class="tg-yw4l">Domain name of your application. Encrypt with Faveo public key</td>
  </tr>
<tr>
    <td class="tg-yw4l">order_number</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Order number of your product. Encrypt with Faveo public key
</td>
  </tr>
<tr>
    <td class="tg-yw4l">serial_key</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Serial key of your product. Ecrypt with faveo public key
</td>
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
{
    "error": "Trying to get property of non-object"
}<br/>
Success : HEADER stream a file
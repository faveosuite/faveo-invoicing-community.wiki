 ### Description:<br/>
Install/Check Update Product
<br/>

### URL: <br/>
api/v2/serial

<br/>

### Parameters:


<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>domain</b></th>
    <th class="tg-yw4l"><b>order_number</b></th>
    <th class="tg-yw4l"><b>serial key</b></th>
   <th class="tg-yw4l"><b>request_type</b></th>
<th class="tg-yw4l"><b>version</b></th>
<th class="tg-yw4l"><b>name</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">Enter the domain</td>
    <td class="tg-yw4l">Enter Product Order No</td>
    <td class="tg-yw4l">Enter Product Serial Key</td>
<td class="tg-yw4l">Install or Check Update?</td>
<td class="tg-yw4l">Current Version</td>
<td class="tg-yw4l">Product name/td>
  </tr>

</table>


### HTTP Method:<br/>
 POST
### Response Format:<br/>
 JSON
### Response:
Return result success/fails

### JSON Response Example:
**Success Response :**
{"status":"success","message":"this-is-an-valid-request"}
<br/>
**Error Response:**
{"status":"fails","message":"this-is-an-invalid-request"}

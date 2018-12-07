  ### Description:<br/>
To Verify Details for Installing or checking the latest Update for the Product, call this API with the required parameters mentioned below.
<br/>

### URL: <br/>
api/v2/serial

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
    <td class="tg-yw4l">Domain</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Optional</td>
<td class="tg-yw4l">Enter Your Domain Name</td>

  </tr>
  <tr>
    <td class="tg-yw4l">Order Number</td>
    <td class="tg-yw4l">Integer</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Enter Order Number Of the Product</td>

  </tr>

  <tr>
    <td class="tg-yw4l">Serial Key</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Enter Serial Key Of the Product</td>

  </tr>

  <tr>
    <td class="tg-yw4l">Request Type</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Is it an 'install' request or 'check_update' request</td>

  </tr>

  <tr>
    <td class="tg-yw4l">Version</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
<td class="tg-yw4l">Enter the Latest Version(Required for 'check_update' type,optional for 'install' type)</td>

  </tr>

  <tr>
    <td class="tg-yw4l">Name</td>
    <td class="tg-yw4l">String</td>
    <td class="tg-yw4l">Required</td>
    <td class="tg-yw4l">Enter the Product Name(Required for 'check_update' type,optional for 'install' type)</td>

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
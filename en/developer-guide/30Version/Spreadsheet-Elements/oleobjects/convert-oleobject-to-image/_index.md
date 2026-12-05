---
title: Convert OLE Object to Image – Aspose.Cells Cloud REST API
description: "Convert embedded OLE objects in Excel to images (PNG, JPEG, TIFF, GIF, EMF, BMP) via Aspose.Cells Cloud API"
linkTitle: Convert OLE Object to Image
type: docs
url: /oleobjects/convert/
aliases: [/convert-oleobject-to-image/]
weight: 40
keywords:
  - convert OLE object to image
  - Aspose.Cells Cloud
  - REST API
  - Excel
  - OLE
  - image conversion
  - PNG
  - JPEG
  - TIFF
  - GIF
  - EMF
  - BMP
ArticleTitle: "Convert OLE Object to Image with Aspose.Cells Cloud REST API"
---
Retrieve an embedded OLE object from a worksheet and return it in the requested image format.

> **Note**: All Aspose.Cells Cloud APIs require HTTPS. HTTP endpoints are unsupported.

## The Get Worksheet OLE Object Web API

```http
GET https://api.aspose.cloud/v3.0/cells/{name}/worksheets/{sheetName}/oleobjects/{objectNumber}
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer" target="_blank">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | Type | Path/Query String/HTTPBody | Required | Description |
|---|---|---|---|---|
| name | String | Path |  | The file name. |
| sheetName | String | Path |  | The worksheet name. |
| objectNumber | Integer | Path |  | The object number. |
| format | String | Query |  | Object conversion format(PNG/TIFF/JPEG/GIF/EMF/BMP). |
| folder | String | Query |  | The folder where the file is situated. |
| storageName | String | Query |  | The storage name where the file is situated. |
### Response

```json
[
  {
    "Name": "Stream",
    "DataType": {
      "Identifier": "File"
    }
  }
]
```

**Sample response headers**

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="result"
```

### Error Responses

| Code | Meaning               | Description                                                              |
| ---- | --------------------- | ------------------------------------------------------------------------ |
| 200  | OK                    | The request completed successfully.                                      |
| 400  | Bad Request           | The request is malformed or one or more parameters are invalid.          |
| 401  | Unauthorized          | Authentication failed, or the JWT token is missing or expired.           |
| 404  | Not Found             | The requested workbook, worksheet, or resource was not found.            |
| 500  | Internal Server Error | The server encountered an unexpected error while processing the request. |

The API returns raw binary image data. Examples for common use cases:

- **Save to file (Linux/macOS)**:

  ```bash
  curl -s "https://api.aspose.cloud/v3.0/cells/.../oleobjects/0?format=jpeg" \
    -H "Authorization: Bearer <token>" > oleobject.jpg
  ```

- **Base64 encode (debugging)**:
  ```bash
  curl -s "https://api.aspose.cloud/v3.0/cells/.../oleobjects/0?format=png" \
    -H "Authorization: Bearer <token>" | base64
  ```

### Example Request (cURL)

```bash
curl -v "https://api.aspose.cloud/v3.0/cells/Embedded_OleObject_Sample_Book1.xlsx/worksheets/Sheet1/oleobjects/0?format=png" \
  -X GET \
  -H "Authorization: Bearer <jwt-token>" \
  -o oleobject.png
```

> **Tip**: Use `-o` to save the image directly. Replace `<jwt-token>` with your valid token.

<details>
<summary><strong>C#</strong></summary>

```csharp
using Aspose.Cells.Cloud.SDK.Api;
using Aspose.Cells.Cloud.SDK.Model.Requests;

var config = new Configuration { AccessToken = "YOUR_JWT_TOKEN" };
var api = new OleObjectsApi(config);
var request = new GetWorksheetOleObjectRequest(
    name: "Embedded_OleObject_Sample_Book1.xlsx",
    sheetName: "Sheet1",
    objectNumber: 0,
    format: "png"
);
var stream = api.GetWorksheetOleObject(request);
using var file = File.Create("oleobject.png");
stream.CopyTo(file);
```

</details>

<details>
<summary><strong>Java</strong></summary>

```java
import com.aspose.cells.cloud.ApiException;
import com.aspose.cells.cloud.api.OleObjectsApi;
import com.aspose.cells.cloud.model.requests.*;
import java.io.FileOutputStream;
import java.io.InputStream;

OleObjectsApi api = new OleObjectsApi();
api.getApiClient().setAccessToken("YOUR_JWT_TOKEN");
GetWorksheetOleObjectRequest req = new GetWorksheetOleObjectRequest(
    "Embedded_OleObject_Sample_Book1.xlsx",
    "Sheet1",
    0,
    "png",
    null,
    null
);
InputStream stream = api.getWorksheetOleObject(req);
try (FileOutputStream out = new FileOutputStream("oleobject.png")) {
    stream.transferTo(out);
}
```

</details>

<details>
<summary><strong>Python</strong></summary>

```python
from asposecellscloud import CellsApi, GetWorksheetOleObjectRequest

api = CellsApi()
api.api_client.configuration.access_token = "YOUR_JWT_TOKEN"
request = GetWorksheetOleObjectRequest(
    name="Embedded_OleObject_Sample_Book1.xlsx",
    sheet_name="Sheet1",
    object_number=0,
    format="png"
)
stream = api.get_worksheet_ole_object(request)
with open('oleobject.png', 'wb') as f:
    f.write(stream.read())
```

</details>

<details>
<summary><strong>Node.js</strong></summary>

```javascript
const { CellsApi, GetWorksheetOleObjectRequest } = require("asposecellscloud");

const api = new CellsApi();
api.apiClient.configuration.accessToken = "YOUR_JWT_TOKEN";

const request = new GetWorksheetOleObjectRequest({
  name: "Embedded_OleObject_Sample_Book1.xlsx",
  sheetName: "Sheet1",
  objectNumber: 0,
  format: "png",
});

api.getWorksheetOleObject(request).then((stream) => {
  const fs = require("fs");
  const writeStream = fs.createWriteStream("oleobject.png");
  stream.pipe(writeStream);
});
```

</details>

<details>
<summary><strong>Go</strong></summary>

```go
package main

import (
    "io"
    "os"
    cells "github.com/aspose-cells-cloud/aspose-cells-cloud-go/v3"
)

func main() {
    cfg := cells.NewConfiguration()
    cfg.AccessToken = "YOUR_JWT_TOKEN"
    api := cells.NewOleObjectsApi(cfg)
    req := cells.GetWorksheetOleObjectRequest{
        Name:         "Embedded_OleObject_Sample_Book1.xlsx",
        SheetName:    "Sheet1",
        ObjectNumber: 0,
        Format:       "png",
    }
    stream, _, err := api.GetWorksheetOleObject(req)
    if err != nil { panic(err) }
    out, _ := os.Create("oleobject.png")
    defer out.Close()
    io.Copy(out, stream)
}
```

</details>

<details>
<summary><strong>PHP</strong></summary>

```php
<?php
require_once 'vendor/autoload.php';
use Aspose\Cells\Cloud\Api\OleObjectsApi;
use Aspose\Cells\Cloud\Model\Requests\GetWorksheetOleObjectRequest;

$config = new \Aspose\Cells\Cloud\Configuration();
$config->setAccessToken('YOUR_JWT_TOKEN');
$apiInstance = new OleObjectsApi($config);
$request = new GetWorksheetOleObjectRequest(
    'Embedded_OleObject_Sample_Book1.xlsx',
    'Sheet1',
    0,
    'png'
);
$stream = $apiInstance->getWorksheetOleObject($request);
file_put_contents('oleobject.png', $stream);
?>
```

</details>

<details>
<summary><strong>Ruby</strong></summary>

```ruby
require 'aspose_cells_cloud'
api = AsposeCellsCloud::OleObjectsApi.new
api.api_client.config.access_token = 'YOUR_JWT_TOKEN'
request = AsposeCellsCloud::GetWorksheetOleObjectRequest.new(
  name: 'Embedded_OleObject_Sample_Book1.xlsx',
  sheet_name: 'Sheet1',
  object_number: 0,
  format: 'png'
)
stream = api.get_worksheet_ole_object(request)
File.open('oleobject.png', 'wb') { |f| f.write(stream) }
```

</details>

<details>
<summary><strong>Perl</strong></summary>

```perl
use AsposeCellsCloud::Api::OleObjectsApi;
use AsposeCellsCloud::Object::GetWorksheetOleObjectRequest;

my $api = AsposeCellsCloud::Api::OleObjectsApi->new();
$api->{api_client}->{config}->{access_token} = 'YOUR_JWT_TOKEN';
my $req = AsposeCellsCloud::Object::GetWorksheetOleObjectRequest->new(
    name => 'Embedded_OleObject_Sample_Book1.xlsx',
    sheet_name => 'Sheet1',
    object_number => 0,
    format => 'png'
);
my $stream = $api->get_worksheet_ole_object(request => $req);
open my $fh, '>', 'oleobject.png' or die $!;
binmode $fh;
print $fh $stream;
close $fh;
```

</details>


## How to Use the Get Worksheet OLE Object API with SDKs?

### API Specification

The <a href="https://reference.aspose.cloud/cells/#/OleObjects/GetWorksheetOleObject" rel="noopener noreferrer">Get Worksheet OLE Object API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="8" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Node.js" tabName6="Python" tabName7="Perl" tabName8="Go" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "ExampleGetWorksheetOleObject.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_GetWorksheetOleObject.java" >}}
{{</tab>}}
{{<tab tabNum="3" >}}
{{<gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Example_GetWorksheetOleObject.php" >}}
{{</tab>}}
{{<tab tabNum="4" >}}
{{<gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Example_GetWorksheetOleObject.rb" >}}
{{</tab>}}
{{<tab tabNum="5" >}}
{{<gist "aspose-cells-cloud-gists" "e82de2e4189bc27ae92abf73c36b4df0" "Example_GetWorksheetOleObject.ts" >}}
{{</tab>}}
{{<tab tabNum="6" >}}
{{<gist "aspose-cells-cloud-gists" "61e922de11e6e7144db88adcad6501c1" "Example_GetWorksheetOleObject.py" >}}
{{</tab>}}
{{<tab tabNum="7" >}}
{{<gist "aspose-cells-cloud-gists" "f82a3a00251e34ff8766116282c8c9ca" "Example_GetWorksheetOleObject.pl" >}}
{{</tab>}}
{{<tab tabNum="8" >}}
{{<gist "aspose-cells-cloud-gists" "2b824d4e13644368d12682856aa49185" "Example_GetWorksheetOleObject.go" >}}
{{</tab>}}
{{< /tabs >}}
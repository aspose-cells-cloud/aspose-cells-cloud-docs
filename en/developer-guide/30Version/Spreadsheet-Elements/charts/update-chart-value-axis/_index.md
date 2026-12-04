---
title: "Aspose.Cells Cloud API - Update Chart Value Axis (POST /valueaxis)"
description: "Learn how to update the value axis of an Excel chart using Aspose.Cells Cloud REST API — including cURL, SDK examples (C#, Java, Python, Node.js), and error codes."
keywords:
  - Aspose.Cells Cloud
  - Update Chart Value Axis
  - REST API
  - Excel chart axis
  - POST valueaxis
  - cURL example
  - SDK
  - JSON payload
  - chart axis settings
weight: 160
url: /update-chart-value-axis/
type: docs
---

The **PostChartValueAxis** API (`POST https://api.aspose.cloud/v3.0/cells/{name}/worksheets/{sheetName}/charts/{chartIndex}/valueaxis`) enables developers to update the value axis of a specific chart in an Excel workbook stored in Aspose.Cells Cloud by sending a request body containing axis properties such as bounds, tick units, and logarithmic scaling—allowing precise control over axis behavior without manual intervention.

**Summary:**  
Modify the value axis of a specific chart in an Excel workbook stored in Aspose Cloud. You can set bounds, tick units, logarithmic scaling, and other axis properties in a single request.

## The Post Chart Value Axis Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/worksheets/{sheetName}/charts/{chartIndex}/valueaxis
```

### Security and Authentication

The API uses **JWT token-based authentication**. Include the token in the `Authorization` header:

```
Authorization: Bearer <jwt token>
```

### Request Parameters

| Parameter Name | Type       | Path/Query String/HTTPBody | Description                                  |
| -------------- | ---------- | -------------------------- | -------------------------------------------- |
| name           | String     | Path                       | The file name.                               |
| sheetName      | String     | Path                       | The worksheet name.                          |
| chartIndex     | Integer    | Path                       | The chart index.                             |
| axis           | class:axis | HTTPBody                   | Axis                                         |
| folder         | String     | Query                      | The folder where the file is situated.       |
| storageName    | String     | Query                      | The storage name where the file is situated. |

### Response

```json
[
  {
    "Name": "CellsCloudResponse",
    "DataType": {
      "Identifier": "Class",
      "Reference": "CellsCloudResponse"
    }
  }
]
```

**Sample response headers**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

**HTTP Status Codes**

| Code | Meaning               | Description                                                              |
| ---- | --------------------- | ------------------------------------------------------------------------ |
| 200  | OK                    | The request completed successfully.                                      |
| 400  | Bad Request           | The request is malformed or one or more parameters are invalid.          |
| 401  | Unauthorized          | Authentication failed, or the JWT token is missing or expired.           |
| 404  | Not Found             | The requested workbook, worksheet, or resource was not found.            |
| 413  | Payload Too Large     | The uploaded file exceeds the allowed size limit.                        |
| 500  | Internal Server Error | The server encountered an unexpected error while processing the request. |

Replace the placeholders with your actual values.

| Placeholder    | Description                                         |
| -------------- | --------------------------------------------------- |
| `{name}`       | Name of the Excel file (e.g., `Book1.xlsx`).        |
| `{sheetName}`  | Worksheet that contains the chart (e.g., `Sheet1`). |
| `{chartIndex}` | Zero-based index of the chart (e.g., `0`).          |

## Request Body Schema (`axis` object)

Only the properties you need to change have to be present.

| Property        | Type    | Required | Description                                             |
| --------------- | ------- | -------- | ------------------------------------------------------- |
| `minimum`       | number  | No       | Lower bound of the axis.                                |
| `maximum`       | number  | No       | Upper bound of the axis.                                |
| `majorUnit`     | number  | No       | Interval between major tick marks.                      |
| `minorUnit`     | number  | No       | Interval between minor tick marks.                      |
| `logBase`       | number  | No       | Base of the logarithm when `isLogarithmic` is `true`.   |
| `isLogarithmic` | boolean | No       | Whether the axis uses a logarithmic scale.              |
| `displayUnit`   | string  | No       | Unit label displayed on the axis (e.g., `"Thousands"`). |
| `tickMark`      | string  | No       | Style of tick marks (`"inside"`, `"outside"`, etc.).    |
| `crossAt`       | number  | No       | Position where the axis crosses the perpendicular axis. |

### Example Request Body

```json
{
  "minimum": 0,
  "maximum": 200,
  "majorUnit": 20,
  "minorUnit": 5,
  "logBase": 10,
  "isLogarithmic": false,
  "displayUnit": "Units",
  "tickMark": "inside",
  "crossAt": 0
}
```

## Example Requests

### cURL

```bash
curl -v "https://api.aspose.cloud/v3.0/cells/Book1.xlsx/worksheets/Sheet1/charts/0/valueaxis?folder=&storageName=" \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <jwt token>" \
  -d '{
        "minimum": 0,
        "maximum": 200,
        "majorUnit": 20,
        "minorUnit": 5,
        "logBase": 10,
        "isLogarithmic": false,
        "displayUnit": "Units",
        "tickMark": "inside",
        "crossAt": 0
      }'
```

## Responses

### Success (200)

```json
{
  "Code": 200,
  "Status": "OK"
}
```

The response type is `CellsCloudResponse`.

**HTTP Status Codes**

| Code | Meaning               | Description                                                  |
| ---- | --------------------- | ------------------------------------------------------------ |
| 200  | OK                    | Axis updated successfully.                                   |
| 400  | Bad Request           | Missing or invalid parameters (e.g., unsupported file type). |
| 401  | Unauthorized          | Invalid or missing JWT token.                                |
| 413  | Payload Too Large     | Uploaded file exceeds size limit.                            |
| 500  | Internal Server Error | Unexpected server error.                                     |

## How to Use the Post Chart Value Axis API with SDKs?

### Post Chart Value Axis API Specification

The <a href="https://reference.aspose.cloud/cells/#/Charts/PostChartValueAxis" rel="noopener noreferrer">Post Chart Value Axis API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:
{{< tabs tabTotal="10" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Python" tabName6="Node.js" tabName7="Android" tabName8="Swift" tabName9="Perl" tabName10="Go" >}}

{{< tab tabNum="1" >}}

```csharp
using Aspose.Cells.Cloud.SDK.Api;
using Aspose.Cells.Cloud.SDK.Model;

var api = new ChartsApi("client_id", "client_secret");
var axis = new Axis()
{
    Minimum = 0,
    Maximum = 200,
    MajorUnit = 20,
    MinorUnit = 5,
    LogBase = 10,
    IsLogarithmic = false,
    DisplayUnit = "Units",
    TickMark = "inside",
    CrossAt = 0
};

var response = api.PostChartValueAxis("Book1.xlsx", "Sheet1", 0, axis);
Console.WriteLine($"Status: {response.Status}");
```

{{< /tab >}}

{{< tab tabNum="2" >}}

```java
import com.aspose.cells.cloud.api.ChartsApi;
import com.aspose.cells.cloud.model.Axis;

ChartsApi api = new ChartsApi("client_id", "client_secret");
Axis axis = new Axis()
        .minimum(0.0)
        .maximum(200.0)
        .majorUnit(20.0)
        .minorUnit(5.0)
        .logBase(10.0)
        .isLogarithmic(false)
        .displayUnit("Units")
        .tickMark("inside")
        .crossAt(0.0);

api.postChartValueAxis("Book1.xlsx", "Sheet1", 0, axis);
System.out.println("Value axis updated.");
```

{{< /tab >}}

{{< tab tabNum="3" >}}

```php
<?php
require 'vendor/autoload.php';

use Aspose\Cells\Cloud\Api\ChartsApi;
use Aspose\Cells\Cloud\Model\Axis;

$api = new ChartsApi('client_id', 'client_secret');
$axis = new Axis([
    'minimum' => 0,
    'maximum' => 200,
    'majorUnit' => 20,
    'minorUnit' => 5,
    'logBase' => 10,
    'isLogarithmic' => false,
    'displayUnit' => 'Units',
    'tickMark' => 'inside',
    'crossAt' => 0
]);

$api->postChartValueAxis('Book1.xlsx', 'Sheet1', 0, $axis);
echo "Value axis updated.\n";
?>
```

{{< /tab >}}

{{< tab tabNum="4" >}}

```ruby
require 'aspose_cells_cloud'

api = AsposeCellsCloud::ChartsApi.new('client_id', 'client_secret')
axis = AsposeCellsCloud::Axis.new(
  minimum: 0,
  maximum: 200,
  majorUnit: 20,
  minorUnit: 5,
  logBase: 10,
  isLogarithmic: false,
  displayUnit: 'Units',
  tickMark: 'inside',
  crossAt: 0
)

api.post_chart_value_axis('Book1.xlsx', 'Sheet1', 0, axis)
puts 'Value axis updated.'
```

{{< /tab >}}

{{< tab tabNum="5" >}}

```python
from asposecellscloud import ChartsApi, Axis

api = ChartsApi('client_id', 'client_secret')
axis = Axis(
    minimum=0,
    maximum=200,
    majorUnit=20,
    minorUnit=5,
    logBase=10,
    isLogarithmic=False,
    displayUnit='Units',
    tickMark='inside',
    crossAt=0
)

api.post_chart_value_axis('Book1.xlsx', 'Sheet1', 0, axis)
print('Value axis updated.')
```

{{< /tab >}}

{{< tab tabNum="6" >}}

```javascript
// Node.js example
const { ChartsApi, Axis } = require("asposecellscloud");

const api = new ChartsApi("client_id", "client_secret");
const axis = new Axis({
  minimum: 0,
  maximum: 200,
  majorUnit: 20,
  minorUnit: 5,
  logBase: 10,
  isLogarithmic: false,
  displayUnit: "Units",
  tickMark: "inside",
  crossAt: 0,
});

api
  .postChartValueAxis("Book1.xlsx", "Sheet1", 0, axis)
  .then((response) => console.log("Value axis updated."))
  .catch((err) => console.error(err));
```

{{< /tab >}}

{{< tab tabNum="7" >}}

```java
// Android (Java) example
ChartsApi api = new ChartsApi("client_id", "client_secret");
Axis axis = new Axis()
        .minimum(0.0)
        .maximum(200.0)
        .majorUnit(20.0)
        .minorUnit(5.0)
        .logBase(10.0)
        .isLogarithmic(false)
        .displayUnit("Units")
        .tickMark("inside")
        .crossAt(0.0);

api.postChartValueAxis("Book1.xlsx", "Sheet1", 0, axis);
```

{{< /tab >}}

{{< tab tabNum="8" >}}

```swift
import AsposeCellsCloud

let api = ChartsApi(clientId: "client_id", clientSecret: "client_secret")
var axis = Axis()
axis.minimum = 0
axis.maximum = 200
axis.majorUnit = 20
axis.minorUnit = 5
axis.logBase = 10
axis.isLogarithmic = false
axis.displayUnit = "Units"
axis.tickMark = "inside"
axis.crossAt = 0

api.postChartValueAxis(name: "Book1.xlsx", sheetName: "Sheet1", chartIndex: 0, axis: axis) { result, error in
    if let error = error {
        print("Error: \(error)")
    } else {
        print("Value axis updated.")
    }
}
```

{{< /tab >}}

{{< tab tabNum="9" >}}

```perl
use Aspose::Cells::Cloud::Api::ChartsApi;
use Aspose::Cells::Cloud::Model::Axis;

my $api  = ChartsApi->new('client_id', 'client_secret');
my $axis = Axis->new(
    minimum        => 0,
    maximum        => 200,
    majorUnit      => 20,
    minorUnit      => 5,
    logBase        => 10,
    isLogarithmic  => JSON::false,
    displayUnit    => 'Units',
    tickMark       => 'inside',
    crossAt        => 0
);

$api->postChartValueAxis('Book1.xlsx', 'Sheet1', 0, $axis);
print "Value axis updated.\n";
```

{{< /tab >}}

{{< tab tabNum="10" >}}

```go
package main

import (
    "context"
    "fmt"
    "github.com/aspose-cells-cloud/aspose-cells-cloud-go/v2/api"
    "github.com/aspose-cells-cloud/aspose-cells-cloud-go/v2/model"
)

func main() {
    cfg := api.NewConfiguration()
    cfg.AddDefaultHeader("client_id", "client_id")
    cfg.AddDefaultHeader("client_secret", "client_secret")
    client := api.NewAPIClient(cfg)

    axis := model.Axis{
        Minimum:       0,
        Maximum:       200,
        MajorUnit:     20,
        MinorUnit:     5,
        LogBase:       10,
        IsLogarithmic: false,
        DisplayUnit:   "Units",
        TickMark:      "inside",
        CrossAt:       0,
    }

    _, err := client.ChartsApi.PostChartValueAxis(context.Background(), "Book1.xlsx", "Sheet1", 0, axis)
    if err != nil {
        fmt.Println("Error:", err)
    } else {
        fmt.Println("Value axis updated.")
    }
}
```

{{< /tab >}}

{{< /tabs >}}


---
title: "Save Excel Workbook – Aspose.Cells Cloud API"
second_title: "Developer Guide"
linkTitle: "Save as"
type: docs
url: /save-an-excel-file-as-other-formats-files/
aliases: [/saveas-other-formats/]
keywords: "Aspose Cells, Excel, Save As, PDF, CSV, JSON, Markdown, REST API"
description: "Save Excel workbooks to PDF, CSV, JSON, Markdown and other formats using Aspose.Cells Cloud REST API."
weight: 30
ArticleTitle: "Save Excel Workbook to PDF, CSV, JSON, Markdown & More with Aspose.Cells Cloud API"
---
The **PostWorkbookSaveAs** API (`POST https://api.aspose.cloud/v3.0/cells/{name}/SaveAs`) enables developers to save an Excel workbook stored in Aspose Cloud storage to over 30 alternative formats—including PDF, Markdown, JSON, XML, CSV, HTML, and more—by specifying a new filename and optional save options, with support for features like auto-fitting rows/columns and custom font handling.

## The Post Workbook Save as Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/SaveAs
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| name | path | String | The workbook name. |
| newfilename | query | String | newfilename to save the result.The `newfilename` should encompass both the filename and extension. |
| saveOptions | httpbody | Class | - |
| isAutoFitRows | query | Boolean | Indicates if Autofit rows in workbook. |
| isAutoFitColumns | query | Boolean | Indicates if Autofit columns in workbook. |
| folder | query | String | The folder where the file is situated. |
| storageName | query | String | The storage name where the file is situated. |
| outStorageName | query | String | The storage name where the output file is situated. |
| checkExcelRestriction | query | Boolean | Whether check restriction of excel file when user modify cells related objects. |
| region | query | String | The regional settings for workbook. |
| pageWideFitOnPerSheet | query | Boolean | The page wide fit on worksheet. |
| pageTallFitOnPerSheet | query | Boolean | The page tall fit on worksheet. |
| onePagePerSheet | query | Boolean | - |
| FontsLocation | query | String | Use Custom fonts. |
| sheetName | query | string | Name of the worksheet to convert. |
| pageIndex | query | string | Index of the page to convert within the specified worksheet (requires `sheetName`). |

**Sample request body (JSON part of multipart request)**
{
"SaveOptions": {
"SaveFormat": "pdf",
"CompressionLevel": 9
}
### Response

```json
[
  {
    "Name": "SaveResponse",
    "DataType": {
      "Identifier": "Class",
      "Reference": "SaveResponse"
    }
  }
]
```

**Sample response headers**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### Error Responses

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request completed successfully. |
| 400 | Bad Request | The request is malformed or one or more parameters are invalid. |
| 401 | Unauthorized | Authentication failed, or the JWT token is missing or expired. |
| 404 | Not Found | The requested workbook, worksheet, or resource was not found. |
| 413 | Payload Too Large | The uploaded file exceeds the allowed size limit. |
| 500 | Internal Server Error | The server encountered an unexpected error while processing the request. |

The API returns a `SaveResponse` object.

## How to Use the Post Workbook Save as API with SDKs?

### Post Workbook Save as API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostWorkbookSaveAs" rel="noopener noreferrer">Post Workbook Save as API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use **cURL** to access Aspose.Cells web services easily. The example below shows how to call the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/sampleBook.xlsx/SaveAs?newfilename=sample.pdf&isAutoFitRows=true&isAutoFitColumns=true" \
  -H "accept: multipart/form-data" \
  -H "Authorization: Bearer <your_jwt_token>"
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "SaveResult": {
    "Documents": [
      {
        "Name": "sample.pdf",
        "Size": 10240,
        "Folder": "output",
        "Storage": "MyStorage"
      }
    ]
  },
  "Code": 200,
  "Status": "OK"
}
```

{{< /tab >}}

{{< /tabs >}}

For other conversion scenarios, see the [Convert Excel to PDF](/cells/convert-excel-file-to-pdf-file/) and [Export Excel to CSV](/cells/convert-excel-file-to-CSV-file/) guides.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="8" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Node.js" tabName6="Python" tabName7="Perl" tabName8="Go" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "ExamplePostWorkbookSaveAs.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostWorkbookSaveAs.java" >}}
{{</tab>}}
{{<tab tabNum="3" >}}
{{<gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Example_PostWorkbookSaveAs.php" >}}
{{</tab>}}
{{<tab tabNum="4" >}}
{{<gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Example_PostWorkbookSaveAs.rb" >}}
{{</tab>}}
{{<tab tabNum="5" >}}
{{<gist "aspose-cells-cloud-gists" "e82de2e4189bc27ae92abf73c36b4df0" "Example_PostWorkbookSaveAs.ts" >}}
{{</tab>}}
{{<tab tabNum="6" >}}
{{<gist "aspose-cells-cloud-gists" "61e922de11e6e7144db88adcad6501c1" "Example_PostWorkbookSaveAs.py" >}}
{{</tab>}}
{{<tab tabNum="7" >}}
{{<gist "aspose-cells-cloud-gists" "f82a3a00251e34ff8766116282c8c9ca" "Example_PostWorkbookSaveAs.pl" >}}
{{</tab>}}
{{<tab tabNum="8" >}}
{{<gist "aspose-cells-cloud-gists" "2b824d4e13644368d12682856aa49185" "Example_PostWorkbookSaveAs.go" >}}
{{</tab>}}
{{< /tabs >}}

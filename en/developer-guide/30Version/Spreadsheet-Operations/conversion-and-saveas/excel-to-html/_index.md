---
title: Convert Excel to HTML
description: Convert an Excel workbook (XLSX, XLS, CSV, etc.) to HTML using Aspose.Cells Cloud API v3.0. Includes cURL examples, SDK support for 8+ languages, and comprehensive error handling.
weight: 100
url: /excel-to-html/
type: docs
---
Aspose.Cells Cloud provides a robust REST endpoint that converts Excel workbooks (XLS, XLSX, CSV, etc.) into HTML documents. The operation returns a **FileInfo** object containing the generated HTML file (name, size, and Base64‑encoded content).

## The Post Convert Workbook to HTML Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/html
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer" target="_blank">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | Type | Path/Query String/HTTPBody | Required | Description |
|---|---|---|---|---|
| File | File | FormData |  | File to upload |
| password | String | Query |  | The password needed to open an Excel file. |
| checkExcelRestriction | Boolean | Query |  | Whether check restriction of excel file when user modify cells related objects. |
| region | String | Query |  | The regional settings for workbook. |
| FontsLocation | String | Query |  | Use Custom fonts. |
| storageName | string | Query | No | Name of the storage where the source file resides. |
### Response

```json
[
  {
    "Name": "FileInfo",
    "DataType": {
      "Identifier": "Class",
      "Reference": "FileInfo"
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

> **Note**: The request must be sent as `multipart/form-data`. The Excel file is the first part of the multipart body.

### Example Request (cURL)

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/html?checkExcelRestriction=true&region=en-US" \
     -H "accept: multipart/form-data" \
     -H "Authorization: Bearer <access-token>" \
     -H "Content-Type: multipart/form-data" \
     -F "File=@/path/to/your_workbook.xlsx"
```

## Where should you use the Post Convert Workbook to HTML API?

- **Web Archiving**: Convert Excel reports to HTML for long-term preservation in web-friendly formats.
- **Legacy System Integration**: Embed Excel data into older web applications without client-side dependencies.
- **Automated Reporting**: Generate dynamic HTML dashboards from Excel templates via CI/CD pipelines.

## How to Use the Post Convert Workbook to HTML API with SDKs?

### API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToHtml" rel="noopener noreferrer">Post Convert Workbook to HTML API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="2" tabID="1" tabName1="C#" tabName2="Java" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToHtml.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToHtml.java" >}}
{{</tab>}}
{{< /tabs >}}
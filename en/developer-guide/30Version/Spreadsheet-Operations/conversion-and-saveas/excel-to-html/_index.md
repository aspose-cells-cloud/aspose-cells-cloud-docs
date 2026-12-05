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

| Parameter Name | In | Type | Required | Description |
|---|---|---|---|---|
| File | formdata | File |  | File to upload |
| password | query | String |  | The password needed to open an Excel file. |
| checkExcelRestriction | query | Boolean |  | Whether check restriction of excel file when user modify cells related objects. |
| region | query | String |  | The regional settings for workbook. |
| FontsLocation | query | String |  | Use Custom fonts. |
| storageName | query | string | No | Name of the storage where the source file resides. |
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

### Form‑Data (Multipart)

| Name     | Type | Required | Description                                                                                      |
| -------- | ---- | -------- | ------------------------------------------------------------------------------------------------ |
| **File** | file | **Yes**  | The Excel workbook to be converted. Must be supplied as the first part of the multipart request. |

## Request Examples

### cURL

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/html?checkExcelRestriction=true&region=en-US" \
     -H "accept: multipart/form-data" \
     -H "Authorization: Bearer <access-token>" \
     -H "Content-Type: multipart/form-data" \
     -F "File=@/path/to/your_workbook.xlsx"
```

## Successful Response

**Status Code:** `200 OK`

| Field         | Type   | Description                                             |
| ------------- | ------ | ------------------------------------------------------- |
| `Filename`    | string | Name of the generated HTML file (e.g., `example.html`). |
| `FileSize`    | int    | Size of the HTML file in bytes.                         |
| `FileContent` | string | Base64‑encoded HTML content.                            |

```json
{
  "Filename": "example.html",
  "FileSize": 12345,
  "FileContent": "base64_encoded_string"
}
```

The response schema is defined by the **FileInfo** model: [/cells/file-info](/cells/file-info/).

### Error Responses

| Code  | Meaning                                                    | Example Payload                                                                                   |
| ----- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `400` | Bad Request – missing/invalid parameters                   | `{ "Code": "BadRequest", "Message": "The 'File' part is required." }`                             |
| `401` | Unauthorized – invalid or missing JWT token                | `{ "Code": "InvalidToken", "Message": "Access token is missing or expired." }`                    |
| `404` | Not Found – source file not found in the specified storage | `{ "Code": "FileNotFound", "Message": "File 'my.xlsx' does not exist in storage 'MyStorage'." }`  |
| `413` | Payload Too Large – uploaded file exceeds the allowed size | `{ "Code": "RequestEntityTooLarge", "Message": "Uploaded file exceeds the 100 MB limit." }`       |
| `429` | Too Many Requests – rate limit exceeded                    | `{ "Code": "TooManyRequests", "Message": "Rate limit of 60 calls per minute exceeded." }`         |
| `500` | Internal Server Error – unexpected server condition        | `{ "Code": "InternalError", "Message": "An unexpected error occurred. Please try again later." }` |

## Rate Limits

| Limit                                            | Description                                                                                                                           |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| **60 requests per minute** per account (default) | Exceeding this limit returns `429 Too Many Requests`. Adjust your client logic or request a higher quota via the Aspose Cloud portal. |

## Use Cases

- **Web Archiving**: Convert Excel reports to HTML for long-term preservation in web-friendly formats.
- **Legacy System Integration**: Embed Excel data into older web applications without client-side dependencies.
- **Automated Reporting**: Generate dynamic HTML dashboards from Excel templates via CI/CD pipelines.

## Related Endpoints

| Endpoint                    | Description                                                                                   |
| --------------------------- | --------------------------------------------------------------------------------------------- |
| `POST /cells/{name}/saveAs` | Save an existing Excel file as HTML (or other formats) directly to storage.                   |
| `GET /cells/{name}`         | Retrieve a workbook already stored as HTML (or other formats) with optional query parameters. |

## How to Use the Post Convert Workbook to HTML API with SDKs?

### Post Convert Workbook to HTML API Specification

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

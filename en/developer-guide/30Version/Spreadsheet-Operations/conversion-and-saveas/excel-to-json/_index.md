---
title: "Excel to JSON"
second_title: "Developer Guide"
linkTitle: "Excel to JSON"
type: docs
url: /convert-excel-file-to-json-file/
keywords: "Aspose.Cells, Excel to JSON, Cloud API, spreadsheet conversion, REST API"
description: "Convert Excel files to JSON using Aspose.Cells Cloud REST API with cURL or SDKs (C#, Java, Python, etc.)."
weight: 100
ArticleTitle: "Convert Excel to JSON using Aspose.Cells Cloud API – Quick Guide"
---
The **PostConvertWorkbookToJson** API (`POST https://api.aspose.cloud/v3.0/cells/convert/json`) does the following: Aspose.Cells Cloud provides robust support for converting Excel files to Json files, a process known for its intricacy. Aspose.Cells Cloud provides REST API which supports converting Excel files to Json files and offers SDKs for multiple programming languages. This REST API converts a spreadsheet file to a JSON‑formatted file.

## The Post Convert Workbook to JSON Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/json
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require [JWT token-based authentication](https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/).

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| File | formdata | File | File to upload |
| password | query | String | The password needed to open an Excel file. |
| checkExcelRestriction | query | Boolean | Whether check restriction of excel file when user modify cells related objects. |
| region | query | String | The regional settings for workbook. |
| FontsLocation | query | String | Use Custom fonts. |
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

The service returns a **FileInfo** object. The important fields are described below:

| Field         | Type    | Description                                                                  |
| ------------- | ------- | ---------------------------------------------------------------------------- |
| `Filename`    | string  | Name of the generated JSON file (e.g., `myWorkbook.json`).                   |
| `FileSize`    | integer | Size of the generated file in bytes.                                         |
| `FileContent` | string  | Base64‑encoded content of the JSON file. Decode to retrieve the actual JSON. |

### Example Response

This REST API converts a spreadsheet file to a JSON‑formatted file.

### Request

#### Example cURL Call

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/json" \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "accept: application/json" \
     -H "Content-Type: multipart/form-data" \
     -F "File=@myWorkbook.xlsx"
```

## Other APIs that implement similar functionality

- **[POST /cells/{name}/saveAs](https://apireference.aspose.cloud/cells/#/SaveAs/PostDocumentSaveAs)** – Saves an Excel file as an HTML file with additional settings and stores the result in the specified storage.
- **[PUT /cells/convert](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook)** – Converts an Excel file to an HTML file with additional settings and returns the result in the response.
- **[GET /cells/{name}](https://apireference.aspose.cloud/cells/#/Workbook/GetWorkBook)** – Retrieves an Excel file; can be used with query parameters to obtain the file in HTML format.

## How to Use the Post Convert Workbook to JSON API with SDKs?

### Post Convert Workbook to JSON API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToJson" rel="noopener noreferrer">Post Convert Workbook to JSON API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use **cURL** command‑line tool to access Aspose.Cells web services easily. The following example shows how to make calls to the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/json" \
     -H "Authorization: Bearer $ACCESS_TOKEN" \
     -H "accept: application/json" \
     -H "Content-Type: multipart/form-data" \
     -F "File=@myWorkbook.xlsx"
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "Filename": "myWorkbook.json",
  "FileSize": 8423,
  "FileContent": "eyJmb3JtYXR0ZWRfZGF0YSI6IH... (base64 string)"
}
```

{{< /tab >}}

{{< /tabs >}}

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="2" tabID="1" tabName1="C#" tabName2="Java" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToJson.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToJson.java" >}}
{{</tab>}}
{{< /tabs >}}

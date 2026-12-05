---
title: "Excel to PNG"
second_title: "Developer Guide"
linkTitle: "Excel to PNG"
type: docs
url: /convert-excel-file-to-png-file/
keywords: "Excel to PNG, Aspose.Cells Cloud, REST API, spreadsheet conversion, PNG format"
description: "Convert Excel to PNG using Aspose.Cells Cloud REST API with JWT auth, SDKs, and cURL examples"
weight: 90
ArticleTitle: "Convert Excel to PNG using Aspose.Cells Cloud REST API"
---
This REST API converts a spreadsheet file to PNG format.

## The Post Convert Workbook to PNG Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/png
```

### **Security and Authentication**

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| File | formdata | File | File to upload |
| password | query | String | The password needed to open an Excel file. |
| checkExcelRestriction | query | Boolean | Whether check restriction of excel file when user modify cells related objects. |
| region | query | String | The regional settings for workbook. |
| datafile | body | data file | The spreadsheet file included in the first part of the multipart request. |
### **Response**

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

The API returns a **FileInfo** object that contains the generated PNG file.

| Field           | Type   | Description                                 |
| --------------- | ------ | ------------------------------------------- |
| **Filename**    | string | Name of the PNG file (e.g., `example.png`). |
| **FileSize**    | int    | Size of the file in bytes.                  |
| **FileContent** | string | Base64‑encoded content of the PNG file.     |

[FileInfo](/cells/file-info/)

## Other APIs Implementing Similar Functions

- **[POST /cells/{name}/saveAs](https://apireference.aspose.cloud/cells/#/SaveAs/PostDocumentSaveAs)** – Saves an Excel file as CSV (or other formats) with additional settings and stores the result.
- **[PUT /cells/convert](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook)** – Converts an Excel file to CSV (or other formats) with optional parameters and returns the result in the response.
- **[GET /cells/{name}](https://apireference.aspose.cloud/cells/#/Workbook/GetWorkBook)** – Retrieves an Excel file and can convert it to CSV (or other formats) on the fly.

## How to Use the Post Convert Workbook to PNG API with SDKs?

### Post Convert Workbook to PNG API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToPNG" rel="noopener noreferrer">Post Convert Workbook to PNG API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use the **cURL** command‑line tool to access Aspose.Cells web services easily. The following example shows how to make calls to the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/png" \
     -H "accept: multipart/form-data" \
     -H "Content-Type: multipart/form-data" \
     -H "x-aspose-client: curl" \
     -d {"File":{}}
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "Filename": "xxxxxx.png",
  "FileSize": xxxx,
  "FileContent": "File Content: base64_encoded_string"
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
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToPNG.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToPNG.java" >}}
{{</tab>}}
{{< /tabs >}}

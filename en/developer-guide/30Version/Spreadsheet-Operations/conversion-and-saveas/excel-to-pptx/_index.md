---
title: "Convert Excel to PPTX using Aspose.Cells Cloud API v3.0"
second_title: "Developer Guide"
linkTitle: "Excel to PPTX"
type: docs
url: /convert-excel-file-to-pptx-file/
keywords: "Aspose, Cells, Excel, PPTX, conversion, REST API, cloud"
description: "Learn how to convert Excel workbooks to PPTX presentations with Aspose.Cells Cloud REST API v3.0. Includes cURL request, SDK code samples, authentication, and error handling."
weight: 90
ArticleTitle: "Convert Excel to PPTX using Aspose.Cells Cloud API v3.0"
---
This REST API converts a spreadsheet file to PPTX format.

## The Post Convert Workbook to Pptx Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/pptx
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
| FontsLocation | query | String | Use Custom fonts. |
| datafile | body | data file | The Excel file included in the first part of the multipart request body. |

**Example multipart request body (simplified):**
--boundary
Content-Disposition: form-data; name="File"; filename="input.xlsx"
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
<binary content of input.xlsx>
Content-Disposition: form-data; name="password"
MyPwd
--boundary--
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

The API returns a **FileInfo** object that contains the generated pptx file.

| Field           | Type   | Description                                   |
| --------------- | ------ | --------------------------------------------- |
| **Filename**    | string | Name of the pptx file (e.g., `example.pptx`). |
| **FileSize**    | int    | Size of the file in bytes.                    |
| **FileContent** | string | Base64‑encoded content of the pptx file.      |

[FileInfo](/cells/file-info/)


_Notes:_ The endpoint supports common Excel formats (`.xlsx`, `.xls`, `.xlsm`). The maximum file size is limited to 50 MB. Conversion may be restricted for workbooks containing macros or protected sheets unless the appropriate parameters are supplied.

## Other APIs that Implement This Function

- **[POST /cells/convert/pdf](https://apireference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToPdf)** – Converts an Excel file to PDF.
- **[POST /cells/convert/png](https://apireference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToPng)** – Converts an Excel file to PNG images.
- **[POST /cells/convert/svg](https://apireference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToSvg)** – Converts an Excel file to SVG format.

## How to Use the Post Convert Workbook to Pptx API with SDKs?

### Post Convert Workbook to Pptx API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToPptx" rel="noopener noreferrer">Post Convert Workbook to Pptx API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use the **cURL** command‑line tool to access Aspose.Cells web services easily. The example below shows how to call the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/pptx?storageName=MyStorage" \
     -H "Authorization: Bearer {access_token}" \
     -H "accept: multipart/form-data" \
     -H "Content-Type: multipart/form-data" \
     -F "File=@/path/to/input.xlsx" \
     -F "password=MyPwd"
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "Filename": "example.pptx",
  "FileSize": 123456,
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
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToPptx.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToPptx.java" >}}
{{</tab>}}
{{< /tabs >}}

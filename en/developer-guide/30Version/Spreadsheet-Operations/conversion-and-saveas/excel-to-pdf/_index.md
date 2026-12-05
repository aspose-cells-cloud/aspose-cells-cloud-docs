---
title: "Convert Excel to PDF – Aspose.Cells Cloud API"
ArticleTitle: "Convert Excel to PDF – Aspose.Cells Cloud API"
second_title: "Developer Guide"
linkTitle: "Convert Excel to PDF"
type: docs
url: /convert-excel-file-to-pdf-file/
aliases: [/convert-excel-file-to-pdf-in-cloud/, /convert/excel-to-pdf/]
keywords: "Aspose, Cells, Excel, PDF, conversion, Cloud API"
description: "Convert Excel workbooks to PDF using Aspose.Cells Cloud REST API with cURL or SDKs (C#, Java, Python, etc.)"
weight: 80
---
This REST API converts a spreadsheet file to a PDF‑format file. **Prerequisites:** Obtain a valid JWT access token, ensure the source Excel file is stored in a supported storage, and have appropriate permissions to invoke the conversion endpoint.

## The Post Convert Workbook to PDF Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/pdf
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
| datafile | body | file | The data file saved as the first part of the multipart content. |

`checkExcelRestriction` defaults to `false` if omitted.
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

[FileInfo](/cells/file-info/)

The response returns a JSON object with file metadata. The PDF file itself can be downloaded using the provided `FileContent` (base64) or via the `FileInfo` link. The API returns a JSON object of type **FileInfo**:

- **FileInfo** – object containing the name, size, and base‑64‑encoded content of the generated **PDF** file.

## Other APIs that implement this function

| **API**        | **Type** | **Description**                                                 | **Swagger Link**                                                                            |
| :------------- | :------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| /cells/convert | PUT      | Converts a workbook from request content to a specified format. | [PutConvertWorkBook](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook) |

[POST /cells/{name}/saveAs](https://apireference.aspose.cloud/cells/#/SaveAs/PostDocumentSaveAs) API lets you save an MS Excel file as a PDF with additional settings and store the result in the storage.

This REST API converts an Excel file to PDF.

[PUT /cells/convert](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook) API lets you convert an MS Excel file to PDF with additional settings and return the result in the response.

[GET /cells/{name}](https://apireference.aspose.cloud/cells/#/Workbook/GetWorkBook) API lets you convert an MS Excel file to PDF with additional settings and return the result in the response.

These [PutConvertWorkBook](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook), [GetWorkBook](https://apireference.aspose.cloud/cells/#/Workbook/GetWorkBook), and [PostDocumentSaveAs](https://apireference.aspose.cloud/cells/#/SaveAs/PostDocumentSaveAs) APIs define a publicly accessible programming interface and allow you to perform REST interactions directly from a web browser.

For additional conversion options, see the [Save Options](/cells/save-options/) page.

## How to Use the Post Convert Workbook to PDF API with SDKs?

### Post Convert Workbook to PDF API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToPDF" rel="noopener noreferrer">Post Convert Workbook to PDF API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

**Request Headers**

| Header        | Type   | Description                                          |
| :------------ | :----- | :--------------------------------------------------- |
| Authorization | string | Bearer token obtained via JWT authentication.        |
| Content-Type  | string | Must be `multipart/form-data` for file upload.       |
| Accept        | string | `application/json` to receive the response metadata. |

You can use the **cURL** command‑line tool to access Aspose.Cells web services easily. Include an access token in the `Authorization` header, then run the request below.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```bash
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/pdf" \
     -H "accept: multipart/form-data" \
     -H "Content-Type: multipart/form-data" \
     -H "Authorization: Bearer <access_token>" \
     -F "datafile=@sample.xlsx"
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "Filename": "xxxxxx.pdf",
  "FileSize": xxxx,
  "FileContent": "File Content: base64_encoded_string"
}
```

{{< /tab >}}

{{< /tabs >}}

Using an SDK can simplify development by handling low‑level details. Please check out the [GitHub repository](https://github.com/aspose-cells-cloud) for a complete list of Aspose.Cells Cloud SDKs.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="2" tabID="1" tabName1="C#" tabName2="Java" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToPdf.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToPdf.java" >}}
{{</tab>}}
{{< /tabs >}}

---
title: "Convert Excel to Markdown"
second_title: "Developer Guide"
linkTitle: "Excel to Markdown"
type: docs
url: /convert-excel-file-to-markdown-file/
keywords: "Excel, Markdown, conversion, Aspose.Cells Cloud, REST API, excel to markdown conversion, aspose cells markdown api, excel markdown export"
description: "Convert Excel files to Markdown via Aspose.Cells Cloud REST API with cURL, SDK examples, and JWT authentication."
weight: 100
ArticleTitle: "Convert Excel to Markdown – Aspose.Cells Cloud API Documentation"
---
This REST API converts a spreadsheet file to a Markdown-format file.

## The Post Convert Workbook to Markdown Web API

```http
POST https://api.aspose.cloud/v3.0/cells/convert/markdown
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

The API returns a JSON object of type **FileInfo**:

- **FileInfo** – object containing the name, size, and base‑64‑encoded content of the generated Markdown file.

### Error Responses

| HTTP Code | Description                                                       | Example JSON Body                               |
| --------- | ----------------------------------------------------------------- | ----------------------------------------------- |
| 401       | Unauthorized – missing or invalid token.                          | `{"error":"Invalid access token."}`             |
| 400       | Bad Request – missing required parameters or invalid file format. | `{"error":"The 'datafile' field is required."}` |
| 500       | Internal Server Error – unexpected server problem.                | `{"error":"An unexpected error occurred."}`     |

## Other APIs that Implement This Function

- **[POST /cells/{name}/saveAs](https://apireference.aspose.cloud/cells/#/SaveAs/PostDocumentSaveAs)** – Saves an Excel file as HTML with additional settings and stores the result.
- **[PUT /cells/convert](https://apireference.aspose.cloud/cells/#/Workbook/PutConvertWorkBook)** – Converts an Excel file to HTML with extra options and returns the result in the response.
- **[GET /cells/{name}](https://apireference.aspose.cloud/cells/#/Workbook/GetWorkBook)** – Retrieves an Excel file and can convert it to HTML with optional settings.

## How to Use the Post Convert Workbook to Markdown API with SDKs?

### Post Convert Workbook to Markdown API Specification

The <a href="https://reference.aspose.cloud/cells/#/Conversion/PostConvertWorkbookToMarkdown" rel="noopener noreferrer">Post Convert Workbook to Markdown API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use the **cURL** command‑line tool to access Aspose.Cells web services easily. The example below shows how to call the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="11" tabName11="Request" tabName12="Response" >}}

{{< tab tabNum="11" >}}

```shell
curl -X POST "https://api.aspose.cloud/v3.0/cells/convert/markdown" \
     -H "accept: multipart/form-data" \
     -H "Content-Type: multipart/form-data" \
     -H "Authorization: Bearer <access_token>" \
     -F "File=@your_excel_file.xlsx"
```

{{< /tab >}}

{{< tab tabNum="12" >}}

```json
{
  "Filename": "example.md",
  "FileSize": 12345,
  "FileContent": "base64_encoded_string"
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
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostConvertWorkbookToMarkdown.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostConvertWorkbookToMarkdown.java" >}}
{{</tab>}}
{{< /tabs >}}

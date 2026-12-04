---
title: "Get Worksheets With Local Spreadsheet"
ArticleTitle: "Get Worksheets With Local Spreadsheet – Aspose.Cells Cloud"
second_title: "Developer Guide"
linkTitle: "Get Worksheets"
type: docs
url: /get-worksheets-with-local-spreadsheet/
aliases: []
keywords: "Aspose.Cells, Worksheets, Local Spreadsheet, API"
description: "Fetches a complete list of worksheets from the currently active local spreadsheet."
weight: 100
---

The **GetWorksheetsWithLocalSpreadsheet** API (`PUT https://api.aspose.cloud/v4.0/cells/spreadsheet/worksheets`) in Aspose.Cells Cloud fetches a complete list of worksheets—including their names and types (e.g., standard, chart, macro)—from the currently active local spreadsheet application via interop or a local API, returning the collection as a structured JSON array; this enables developers to populate a worksheet selector UI or audit spreadsheet contents by uploading the file via form data.

## The Get Worksheets with Local Spreadsheet Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/spreadsheet/worksheets
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | Type   | Path/Query String/HTTPBody | Description                                                                                                                             |
| -------------- | ------ | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Spreadsheet    | File   | FormData                   | Upload spreadsheet file.                                                                                                                |
| region         | String | Query                      | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password       | String | Query                      | The password for opening spreadsheet file.                                                                                              |

### Response

```json
[
  {
    "Name": "String",
    "DataType": {
      "Identifier": "String"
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

| Code | Meaning           | Description                                                   |
| ---- | ----------------- | ------------------------------------------------------------- |
| 200  | OK                | The request completed successfully.                           |
| 400  | Bad Request       | Invalid url.                                                  |
| 401  | Unauthorized      | Authentication has failed, or no credentials were provided.   |
| 404  | Not Found         | Source file not accessible.                                   |
| 413  | Payload Too Large | The uploaded file exceeds the allowed size limit.             |
| 500  | Server Error      | The spreadsheet has encountered an anomaly in obtaining data. |

**Response Status Codes**

This endpoint accesses the local spreadsheet application (e.g., Excel) via interop or a local API, collects the name and type (e.g., standard, chart, macro) of every worksheet, and returns the collection as a structured JSON array. It is typically used to populate a worksheet selector UI or to audit spreadsheet contents.

### Request Body Parameter

| Parameter Name | Type | Description              |
| -------------- | ---- | ------------------------ |
| Spreadsheet    | File | Upload spreadsheet file. |

## How to Use the Get Worksheets with Local Spreadsheet API with SDKs?

### Get Worksheets with Local Spreadsheet API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/Management/GetWorksheetsWithLocalSpreadsheet" rel="noopener noreferrer">Get Worksheets with Local Spreadsheet API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use the cURL command-line tool to access Aspose.Cells Cloud web services easily. The following example shows how to make calls to the Cloud API with cURL.

{{< tabs tabTotal="2" tabID="1" tabName1="Request" tabName2="Response" >}}

{{< tab tabNum="1" >}}

```bash
# Use HTTPS for a secure connection
curl -v "https://api.aspose.cloud/v4.0/cells/spreadsheet/worksheets?region=en-US&password=yourPassword" \
  -X PUT \
  -H "Content-Type: multipart/form-data" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <jwt token>" \
  -F 'Spreadsheet=@example.xlsx'
```

{{< /tab >}}

{{< tab tabNum="2" >}}

```json
{
  "Worksheets": [
    {
      "Name": "Sheet1",
      "Id": 0,
      "Type": "Standard"
    },
    {
      "Name": "Chart1",
      "Id": 1,
      "Type": "Chart"
    }
    // ... additional worksheets
  ]
}
```

{{< /tab >}}

{{< /tabs >}}

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

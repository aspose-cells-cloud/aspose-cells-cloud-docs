---
title: "GetMergedCellsInWorksheet"
ArticleTitle: "Get Merged Cells in Worksheet – Aspose.Cells Cloud API"
second_title: "Developer Guide"
linkTitle: "Get Merged Cells In Worksheet"
type: docs
url: /get-merged-cells-in-worksheet/
aliases: []
keywords: "Aspose Cells, merged cells, worksheet, API"
description: "Get all merged cell area from a local spreadsheet worksheet."
weight: 100
---

The **GetMergedCellsInWorksheet** API (`PUT https://api.aspose.cloud/v4.0/cells/spreadsheet/mergedcells`) in Aspose.Cells Cloud retrieves all merged cell areas from a specified worksheet in a local spreadsheet file uploaded via the request body; it accepts the worksheet name as a required query parameter and optionally supports locale settings, password-protected files, and returns a JSON array of CellArea objects defining each merged region.

## The Get Merged Cells in Worksheet Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/spreadsheet/mergedcells
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | Type   | Path/Query String/HTTPBody | Description                                                                                                                             |
| -------------- | ------ | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Spreadsheet    | File   | FormData                   | Upload spreadsheet file.                                                                                                                |
| worksheet      | String | Query                      | -                                                                                                                                       |
| region         | String | Query                      | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password       | String | Query                      | The password for opening spreadsheet file.                                                                                              |

### Response

```json
[
  {
    "Name": "CellArea[]",
    "DataType": {
      "Identifier": "Array"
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

**Response Status Codes**

Get all merged cell area from a local spreadsheet worksheet.

### Request Body Parameter

| Parameter Name | Type | Description                                                                                         |
| -------------- | ---- | --------------------------------------------------------------------------------------------------- |
| N/A            | N/A  | This operation does not accept a JSON body; the spreadsheet file is sent via `multipart/form-data`. |

## How to Use the Get Merged Cells in Worksheet API with SDKs?

### Get Merged Cells in Worksheet API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/Management/GetMergedCellsInWorksheet" rel="noopener noreferrer">Get Merged Cells in Worksheet API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

You can use the cURL command-line tool to access Aspose.Cells web services easily. The following example shows how to make calls to the Cloud API with cURL.

{< tabs tabTotal="2" tabID="1" tabName1="Request" tabName2="Response" >}

{< tab tabNum="1" >}

```bash
# Use HTTPS for a secure connection
curl -v "https://api.aspose.cloud/v4.0/cells/spreadsheet/mergedcells?worksheet=Sheet1&region=en-US&password=MyPassword" \
  -X PUT \
  -H "Content-Type: multipart/form-data" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer <jwt token>" \
  -F 'Spreadsheet=@example.xlsx'
```

{< /tab >}

{< tab tabNum="2" >}

```json
[
  {
    "Column": 1,
    "ColumnCount": 3,
    "Row": 5,
    "RowCount": 2
  },
  {
    "Column": 6,
    "ColumnCount": 2,
    "Row": 10,
    "RowCount": 4
  }
]
```

{< /tab >}

{< /tabs >}

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

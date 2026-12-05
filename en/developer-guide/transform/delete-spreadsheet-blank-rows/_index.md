---
title: "Delete Blank Rows in Excel | Aspose.Cells Cloud API"
second_title: "Document"
ArticleTitle: "How to Delete All Blank/Empty Rows in Excel – Complete Data Cleanup Guide"
linkTitle: "Delete Blank Rows"
type: docs
url: /delete-spreadsheet-blank-rows/
keywords: ["Aspose.Cells", "Excel API", "delete blank rows"]
description: "Delete blank rows from Excel files using Aspose.Cells Cloud API for data cleaning and batch processing"
weight: 100
---
Automatically delete all blank rows from Excel spreadsheets using Aspose.Cells Cloud API. Our intelligent API detects and removes rows that contain no data, formulas, comments, or objects while preserving all other content. It supports batch processing, cloud automation, and seamless integration for enterprise data‑cleaning workflows.

## The Remove Spreadsheet Blank Rows Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/remove/blank-rows
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.com/cells-cloud/authentication/" rel="noopener noreferrer" target="_blank">JWT token-based authentication</a>.

```bash
-H "Authorization: Bearer {access_token}"
```

### Request Parameters

| Parameter Name | Type | Path/Query String/HTTPBody | Description |
|---|---|---|---|
| Spreadsheet | File | FormData | Upload spreadsheet file. |
| outPath | String | Query | (Optional) The folder path where the workbook is stored. The default is null. |
| outStorageName | String | Query | Output file Storage Name. |
| region | String | Query | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password | String | Query | The password for opening spreadsheet file. |
### Response

```json
[
  {
    "Name": "ResponseFile",
    "DataType": {
      "Identifier": "File",
      "Reference": "Stream"
    }
  }
]
```

**Sample response headers**

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="result"
```

### Error Responses

| Code | Meaning           | Description                                                   |
| ---- | ----------------- | ------------------------------------------------------------- |
| 200  | OK                | The request completed successfully.                           |
| 400  | Bad Request       | Invalid url.                                                  |
| 401  | Unauthorized      | Authentication has failed, or no credentials were provided.   |
| 404  | Not Found         | Source file not accessible.                                   |
| 413  | Payload Too Large | The uploaded file exceeds the allowed size limit.             |
| 500  | Server Error      | The spreadsheet has encountered an anomaly in obtaining data. |

The API returns a JSON array containing a reference to the processed file.

The `DeleteSpreadsheetBlankRows` operation is exposed via the following REST endpoint:

## Why should you use the Remove Spreadsheet Blank Rows API?

- **Developer‑Friendly** – SDKs are available for multiple languages, reducing development effort compared with building custom solutions.
- **Reduced Labor Costs** – Eliminates the need for manual spreadsheet cleanup or dedicated staff.
- **Pay‑per‑Use** – You only pay for the API calls you actually make.
- **Zero Maintenance Costs** – No servers to manage, no software updates, and no compatibility concerns.

## How to Use the Remove Spreadsheet Blank Rows API with SDKs?

### API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/Transform/RemoveSpreadsheetBlankRows" rel="noopener noreferrer">Remove Spreadsheet Blank Rows API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

All SDK examples assume `Aspose.Cells.Cloud.Client` is initialized with client ID/secret.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.
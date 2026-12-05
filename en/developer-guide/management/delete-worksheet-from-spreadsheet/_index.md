---
url: /delete-worksheet-from-spreadsheet/
title: "Delete Excel Worksheet via REST API | Aspose.Cells Cloud"
linkTitle: "Delete Worksheet"
description: "Delete Excel worksheet programmatically using Aspose.Cells Cloud REST API with JWT authentication and SDK examples."
keywords: "delete worksheet Excel API, remove sheet from workbook, Excel cloud API, Aspose.Cells Cloud delete sheet, REST API remove Excel sheet"
weight: 100
type: docs
ArticleTitle: "Delete Excel Worksheet via Aspose.Cells Cloud REST API"
---
Programmatically delete worksheets from Excel workbooks using Aspose.Cells Cloud API. Safely remove single or multiple sheets, clean up workbook structure, and automate spreadsheet optimization. RESTful API for enterprise-grade Excel management and document-processing workflows.

## The Delete Worksheet From Spreadsheet Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/spreadsheet/delete/worksheet
```

### Security and Authentication

The Aspose.Cells Cloud APIs require [JWT token-based authentication](https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/). Obtain a bearer token before making requests.

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| Spreadsheet | formdata | File | Upload spreadsheet file. |
| sheetName | query | String | Specifies the name or identifier of the worksheet to be deleted. This parameter is required and must match the name of an existing worksheet in the workbook. |
| outPath | query | String | (Optional) The folder path where the workbook is stored. The default is null. |
| outStorageName | query | String | Output file Storage Name. |
| region | query | String | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password | query | String | The password for opening spreadsheet file. |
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

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request completed successfully. |
| 400 | Bad Request | Invalid url. |
| 401 | Unauthorized | Authentication has failed, or no credentials were provided. |
| 404 | Not Found | Source file not accessible. |
| 413 | Payload Too Large | The uploaded file exceeds the allowed size limit. |
| 500 | Server Error | The spreadsheet has encountered an anomaly in obtaining data. |

```http
DELETE "https://api.aspose.cloud/v4.0/cells/spreadsheet/delete/worksheet?sheetName={sheetName}&outPath={outPath}&outStorageName={outStorageName}&region={region}&password={password}"
```

> **Note**: While REST semantics typically favor `DELETE` for removal operations, Aspose.Cells Cloud v4.0 currently implements this endpoint using `PUT` for idempotency guarantees. Backend behavior remains consistent across retries.

## Use Cases: When to Delete Worksheets via Aspose.Cells Cloud API

- **Automated Report Post-Processing**  
  After generating a final financial report, automatically remove intermediate worksheets used for temporary calculations, keeping the final file clean and professional.

- **Dynamic Template Cleanup**  
  When users generate customized documents (e.g., quotations) from a template, delete optional pages that were not selected during personalization.

- **Workflow Archiving Optimization**  
  After project completion or audit, remove draft or collaboration worksheets, retaining only the final version for compliance and storage efficiency.

## Benefits of Using Aspose.Cells Cloud API for Worksheet Deletion

- **No Local Infrastructure Required**  
  Aspose handles server scaling, patching, and high availability—no infrastructure management needed.

- **Developer-Friendly SDKs**  
  Pre-built SDKs for C#, Java, PHP, Ruby, Node.js, Python, Perl, and Go reduce development time and abstract low-level REST details.

- **Pay-as-You-Go Pricing**  
  No upfront investment—only pay for actual API calls consumed.

- **Enterprise-Grade Reliability**  
  Designed for production workloads with SLA-backed uptime and robust error handling.

## How to Use the Delete Worksheet API

### Using cURL

```bash
curl -X DELETE "https://api.aspose.cloud/v4.0/cells/spreadsheet/delete/worksheet?sheetName=Sheet1&outPath=/output/output.xlsx" \
     -H "Authorization: Bearer {access_token}" \
     -H "Content-Type: multipart/form-data" \
     -F "Spreadsheet=@/path/to/input.xlsx"
```

> **Note**: Replace `{access_token}` with a valid JWT token obtained via `/oauth2/token`. See [Quickstart: Get Your App SID and Key](https://docs.aspose.cloud/total/getting-started/quickstart/) for details.

## How to Use the Delete Worksheet From Spreadsheet API with SDKs?

### Delete Worksheet From Spreadsheet API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/Management/DeleteWorksheetFromSpreadsheet" rel="noopener noreferrer">Delete Worksheet From Spreadsheet API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

SDKs provide idiomatic wrappers to simplify authentication, serialization, and error handling. Examples below demonstrate deletion in multiple languages.

> **Tip**: All SDK source code is available on [GitHub](https://github.com/aspose-cells-cloud) under the MIT license.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

---
url: /replace-content-in-remote-spreadsheet/
title: "Bulk Text Replacement in Remote Excel Files – Find & Replace API"
linkTitle: "Replace content in Remote Spreadsheet"
type: docs
keywords: "Aspose.Cells Cloud, replace content, remote spreadsheet, find and replace API, cloud Excel, bulk text replacement"
description: "Replace text in remote Excel ranges via Aspose.Cells Cloud REST API with OAuth2 authentication"
weight: 100
ArticleTitle: "Aspose.Cells Cloud API: Bulk Replace Text in Remote Excel Ranges"
---
Perform bulk text replacement across remote Excel files stored in cloud storage such as AWS S3 or Azure Blob. Use this REST API endpoint to efficiently locate and update text across an entire workbook or specific ranges—without downloading or manually editing files.

## The Replace Content in Remote Spreadsheet Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/{name}/replace/content
```

### **Security and Authentication**

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

---

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| name | path | String | The name of the workbook file to be replace. |
| searchText | query | String | Specify the search content. |
| replaceText | query | String | Specify the replace content. |
| folder | query | String | The folder path where the workbook is stored. |
| storageName | query | String | (Optional) The name of the storage if using custom cloud storage. Use default storage if omitted. |
| region | query | String | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password | query | String | The password for opening spreadsheet file. |

---
### Response

```json
[
  {
    "Name": "CellsCloudResponse",
    "DataType": {
      "Identifier": "Class",
      "Reference": "CellsCloudResponse"
    }
  }
]
```

**Sample response headers**

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### Response

```json
[
  {
    "Name": "CellsCloudResponse",
    "DataType": {
      "Identifier": "Class",
      "Reference": "CellsCloudResponse"
    }
  }
]
```

### Error Responses

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request completed successfully. |
| 400 | Bad Request | Invalid url. |
| 401 | Unauthorized | Authentication has failed, or no credentials were provided. |
| 404 | Not Found | Source file not accessible. |
| 500 | Server Error | The spreadsheet has encountered an anomaly in obtaining data. |

## Example Request

```bash
curl -X PUT \
  'https://api.aspose.cloud/v4.0/cells/report.xlsx/replace/content?searchText=Q1&replaceText=Q2&folder=documents/quarterly&region=en-US' \
  -H 'Authorization: Bearer <your_access_token>' \
  -H 'Content-Type: application/json'
```

---

## Response

A successful response returns the `CellsCloudResponse` object with operation status:

```json
{
  "Code": 200,
  "Status": "OK",
  "Result": {
    "ReplacedCount": 5,
    "ReplacedRanges": ["A3", "A7", "B12", "C4", "D19"]
  }
}
```

| Field            | Type    | Description                                            |
| ---------------- | ------- | ------------------------------------------------------ |
| `ReplacedCount`  | Integer | Total number of text replacements performed.           |
| `ReplacedRanges` | Array   | Array of cell coordinates where replacements occurred. |

### Error Responses

| Code | Meaning           | Description                                                   |
| ---- | ----------------- | ------------------------------------------------------------- |
| 200  | OK                | The request completed successfully.                           |
| 400  | Bad Request       | Invalid url.                                                  |
| 401  | Unauthorized      | Authentication has failed, or no credentials were provided.   |
| 404  | Not Found         | Source file not accessible.                                   |
| 413  | Payload Too Large | The uploaded file exceeds the allowed size limit.             |
| 500  | Server Error      | The spreadsheet has encountered an anomaly in obtaining data. |

## When to Use This API

- **Targeted Range Updates** – Replace text only within a defined cell range (e.g., update Q1 values in a financial model without affecting headers or totals).
- **Template Personalization** – Inject region-specific values (e.g., currency, date format) into cloud-based templates.
- **Cross-Environment Sync** – Maintain consistency across regional deployments (e.g., replace `"USD"` with `"EUR"` in EU-based workbooks).
- **Data Validation Cleanup** – Standardize inconsistent entries (e.g., replace `"N/A"`, `"n/a"`, `"NA"` with `"Missing"` in a region-agnostic way using `region=en-US`).

## Why Use Aspose.Cells Cloud for Text Replacement?

- **Zero Latency** – All processing occurs in the cloud; no local file I/O required.
- **Formatting Preservation** – Cell styles, formulas, charts, and conditional formatting remain intact.
- **Scalable** – Replace text across hundreds of workbooks in parallel via API orchestration.
- **Developer-Friendly** – Use native SDKs for rapid integration.
- **Secure** – OAuth2 authentication and encrypted data-in-transit (TLS 1.2+).
- **Pay-Per-Use** – No infrastructure costs or maintenance overhead.

## Code Examples

### Python (Aspose.Cells Cloud SDK)

```python
from asposecellscloud.api import CellsApi
from asposecellscloud.models import ReplaceTextOptions

# Initialize API
cells_api = CellsApi(client_id, client_secret)

# Replace "Q1" with "Q2" in range A1:D20 of Sheet1
response = cells_api.cells_replace_content(
    name="report.xlsx",
    search_text="Q1",
    replace_text="Q2",
    worksheet="Sheet1",
    cell_area="A1:D20",
    folder="documents/quarterly",
    region="en-US"
)

print(f"Replaced {response.body.replaced_count} occurrences.")
```

### Node.js (Aspose.Cells Cloud SDK)

```javascript
const { CellsApi } = require("asposecellscloud");

const cellsApi = new CellsApi(
  process.env.ASPOSE_CLOUD_CLIENT_ID,
  process.env.ASPOSE_CLOUD_CLIENT_SECRET,
);

const response = await cellsApi.cellsReplaceContent("report.xlsx", "Q1", "Q2", {
  worksheet: "Sheet1",
  cellArea: "A1:D20",
  folder: "documents/quarterly",
  region: "en-US",
});

console.log(`Replaced ${response.body.replacedCount} occurrences.`);
```

## How to Use the Replace Content in Remote Spreadsheet API with SDKs?

### Replace Content in Remote Spreadsheet API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/Search/ReplaceContentInRemoteSpreadsheet" rel="noopener noreferrer">Replace Content in Remote Spreadsheet API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

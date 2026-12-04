---
url: /merge-spreadsheets/
title: "Merge Multiple Excel Files into One Spreadsheet – Aspose.Cells Cloud API"
linkTitle: "Batch Merge Spreadsheets"
type: docs
keywords:
  - "Aspose.Cells Cloud API"
  - "merge spreadsheets"
  - "batch Excel merge"
  - "combine workbooks"
  - "Excel to PDF merge"
  - "ODS merge tool"
  - "CSV consolidation API"
description: "Merge spreadsheets using Aspose.Cells Cloud API — batch combine Excel, CSV, ODS files into one workbook and export to 30+ formats (PDF, HTML, etc.) with REST endpoint, cURL, and SDK examples."
weight: 100
ArticleTitle: "Merge Multiple Excel Files with Aspose.Cells Cloud API – Batch Combine Spreadsheets"
---

The **MergeSpreadsheets** API (`PUT https://api.aspose.cloud/v4.0/cells/merge/spreadsheet`) enables developers to combine multiple local Excel, CSV, or ODS files into a single workbook using Aspose.Cells Cloud, supporting output formats such as XLSX, CSV, PDF, and over 30 others; the operation processes files cloud-side without requiring prior upload to cloud storage and allows configuration of output format, worksheet layout (e.g., merging all data into one sheet), and regional settings.

## Overview

This API endpoint enables developers to merge multiple spreadsheet files from the local file system into a unified workbook and export the result in a target format—without requiring prior upload to cloud storage. The operation is processed entirely in the cloud, ensuring scalability and minimal local resource usage.

### Supported Output Formats

XLSX, XLS, CSV, ODS, PDF, HTML, MHTML, TXT, TSV, XLSB, XLSM, XLTM, XLTX, DIF, SYLK, SLK, XPM, PNG, JPG, BMP, TIFF, GIF, EMF, SVG

> **Note**: Format availability may vary by region and plan. See [Supported Formats](https://docs.aspose.cloud/cells/) for the latest list.

## The Merge Spreadsheets Web API

```http
PUT https://api.aspose.cloud/v4.0/cells/merge/spreadsheet
```

### Security and Authentication

All requests require JWT token-based authentication. Obtain your access token via OAuth 2.0 as described in our [Authentication Guide](https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/){rel="noopener noreferrer" target="\_blank"}.

### Request Parameters

| Parameter Name  | Type    | Path/Query String/HTTPBody | Description                                                                                                                             |
| --------------- | ------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Spreadsheet     | File    | FormData                   | Upload spreadsheet file.                                                                                                                |
| outFormat       | String  | Query                      | The out file format.                                                                                                                    |
| mergeInOneSheet | Boolean | Query                      | Whether to combine all data into a single worksheet.                                                                                    |
| outPath         | String  | Query                      | (Optional) The folder path where the workbook is stored. The default is null.                                                           |
| outStorageName  | String  | Query                      | Output file Storage Name.                                                                                                               |
| fontsLocation   | String  | Query                      | Use Custom fonts.                                                                                                                       |
| region          | String  | Query                      | Spreadsheet region/language setting (e.g., `en-US`, `fr-FR`). Influences number formatting, date parsing, and locale‑specific behavior. |
| password        | String  | Query                      | The password for opening spreadsheet file.                                                                                              |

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

**HTTP Status Codes**

| Code | Meaning           | Description                                                   |
| ---- | ----------------- | ------------------------------------------------------------- |
| 200  | OK                | The request completed successfully.                           |
| 400  | Bad Request       | Invalid url.                                                  |
| 401  | Unauthorized      | Authentication has failed, or no credentials were provided.   |
| 404  | Not Found         | Source file not accessible.                                   |
| 413  | Payload Too Large | The uploaded file exceeds the allowed size limit.             |
| 500  | Server Error      | The spreadsheet has encountered an anomaly in obtaining data. |

On success, the API returns the merged workbook as a binary stream.

**Success Response**

**Error Responses**

| Code  | Meaning               | Description                                                              |
| ----- | --------------------- | ------------------------------------------------------------------------ |
| `400` | Bad Request           | Missing/invalid parameters, unsupported file type, or malformed request. |
| `401` | Unauthorized          | Invalid or missing JWT token.                                            |
| `404` | Not Found             | Source file inaccessible or storage path invalid.                        |
| `413` | Payload Too Large     | One or more uploaded files exceed the 2 GB limit.                        |
| `500` | Internal Server Error | Unexpected server-side failure during processing.                        |

### Usage Examples

#### Using cURL

```bash
curl -X PUT "https://api.aspose.cloud/v4.0/cells/merge/spreadsheet?outFormat=PDF&mergeInOneSheet=true" \
  -H "Authorization: Bearer {access_token}" \
  -F "Spreadsheet=@/path/to/Book1.xlsx" \
  -F "Spreadsheet=@/path/to/Book2.xlsx" \
  -o merged_report.pdf
```

## When to Use the Merge Spreadsheet API

### Education & Research

- **Grading Workflows** – Consolidate student submissions for batch annotation.
- **Research Data** – Merge experimental datasets across departments or labs.
- **Curriculum Development** – Combine chapter exercises into a single workbook.

### Business & Data Operations

- **Report Consolidation** – Aggregate weekly departmental reports into a master dashboard.
- **Data Enrichment** – Merge raw CSV exports with reference data before analysis.
- **Template Automation** – Fill preformatted templates with merged data from multiple sources.

### Development & DevOps

- **Test Data Generation** – Assemble test case spreadsheets for CI/CD pipelines.
- **Log Analysis** – Combine system log reports across environments into one view.
- **Config Management** – Unify configuration spreadsheets for cross-platform deployments.

> **Tip**: For large-scale or recurring merges, consider scheduling via the [Aspose.Cells Cloud SDK for Python](/cells/available-sdks/aspose-cells-cloud-python/) or [Node.js](/cells/available-sdks/aspose-cells-cloud-node/).

## Why Use Aspose.Cells Cloud API?

- **Efficiency** – Merge 10+ files in under 2 seconds (tested on 10 MB inputs).
- **Flexibility** – Convert to 30+ formats in a single call.
- **Developer Productivity** – SDKs reduce implementation time by up to 60% compared to custom solutions [[case study](/cells/merge-spreadsheets/)].
- **Cost Control** – Pay-per-use pricing; no infrastructure or maintenance costs.
- **Security** – End-to-end TLS encryption, GDPR-compliant data handling, and role-based access control.

> **Note**: File size is limited to 2 GB per request. For larger workbooks, use [chunked upload](/cells/upload-file/) or contact support.

## Limitations & Best Practices

| Limitation                              | Recommendation                                      |
| --------------------------------------- | --------------------------------------------------- |
| Max 2 GB per request                    | Split large files before merging                    |
| No support for VBA macros               | Remove macros before upload or use `XLSM` as output |
| Sheet name collisions may occur         | Enable `mergeInOneSheet=true` for unique output     |
| Custom fonts required for PDF rendering | Specify `fontsLocation` for accurate output         |

## How to Use the Merge Spreadsheets API with SDKs?

### Merge Spreadsheets API Specification

The <a href="https://reference.aspose.cloud/cells/?urls.primaryName=API+v4#/DataProcessing/MergeSpreadsheets" rel="noopener noreferrer">Merge Spreadsheets API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

{{< tabs tabTotal="8" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Node.js" tabName6="Python" tabName7="Perl" tabName8="Go" >}}
{{< tab tabNum="1" >}}
{{< gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example40_MergeSpreadsheets.cs" >}}
{{< /tab >}}
{{< tab tabNum="2" >}}
{{< gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example40_MergeSpreadsheets.java" >}}
{{< /tab >}}
{{< tab tabNum="3" >}}
{{< gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Example40_MergeSpreadsheets.php" >}}
{{< /tab >}}
{{< tab tabNum="4" >}}
{{< gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Example40_MergeSpreadsheets.rb" >}}
{{< /tab >}}
{{< tab tabNum="5" >}}
{{< gist "aspose-cells-cloud-gists" "e82de2e4189bc27ae92abf73c36b4df0" "Example40_MergeSpreadsheets.ts" >}}
{{< /tab >}}
{{< tab tabNum="6" >}}
{{< gist "aspose-cells-cloud-gists" "61e922de11e6e7144db88adcad6501c1" "Example40_MergeSpreadsheets.py" >}}
{{< /tab >}}
{{< tab tabNum="7" >}}
{{< gist "aspose-cells-cloud-gists" "f82a3a00251e34ff8766116282c8c9ca" "Example40_MergeSpreadsheets.pl" >}}
{{< /tab >}}
{{< tab tabNum="8" >}}
{{< gist "aspose-cells-cloud-gists" "2b824d4e13644368d12682856aa49185" "Example40_MergeSpreadsheets.go" >}}
{{< /tab >}}
{{< /tabs >}}

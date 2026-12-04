---
title: "Import 2 Dimension String Array into Excel Worksheet"
second_title: "Developer Guide"
linkTitle: "Import 2 dimension string array"
type: docs
url: /import-a-2d-string-array-into-excel-worksheet/
aliases: [/import-2dimension-string-array-into-excel-worksheet/, /import-2dimension-string-array-into-worksheet/, /import-data/-2dimension-string-array/, /import-data/2dimension-string-array/, /import/2dimension-string-array/, /import-a-2D-string-array-into-excel-worksheet/]
keywords: "Aspose.Cells Cloud, import 2D string array, Excel, REST API, SDK"
description: "Learn how to use Aspose.Cells Cloud REST API to import a two‑dimensional string array into an Excel worksheet. Includes request format, parameter details, and SDK code examples for C#, PHP, and Ruby."
weight: 100
ArticleTitle: "Import 2D String Array into Excel Worksheet via Aspose.Cells Cloud REST API"
---

This REST API **imports a two‑dimensional string array** into an Excel worksheet.

The request is an HTTP request with multipart content (see [RFC 2046](http://tools.ietf.org/html/rfc2046#page-17) or [RFC 1341](http://www.w3.org/Protocols/rfc1341/7_2_Multipart.html)). The first part of the multipart content contains the `Import2DimensionStringArrayOption` data and the second part contains the data file.

## REST API

```bash
POST https://api.aspose.cloud/v3.0/cells/import
POST https://api.aspose.cloud/v3.0/cells/{name}/importdata
```

### **Security and Authentication**

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

The important parameters are described in the following table:

### **Import2DimensionStringArrayOption**

| Parameter Name       | Type                | Description                                                                   |
| -------------------- | ------------------- | ----------------------------------------------------------------------------- |
| FirstRow             | int                 | Zero‑based index of the row where the import starts.                          |
| FirstColumn          | int                 | Zero‑based index of the column where the import starts.                       |
| Data                 | String[,]           | Two‑dimensional array containing the string values to be imported.            |
| DestinationWorksheet | string              | Name of the worksheet that will receive the imported data.                    |
| IsInsert             | string (true/false) | If **true**, the data is inserted and existing cells are shifted accordingly. |
| ImportDataType       | string              | Specifies the data type; for this operation use `TwoDimensionStringArray`.    |
| Source               | FileSource          | Indicates the data file location when the `BatchData` parameter is null.      |

### Example Request Body

```json
{
  "Data": [
    ["1.0", "2.9"],
    ["2.0", "2.1"]
  ],
  "DestinationWorksheet": "Sheet2",
  "FirstRow": 1,
  "FirstColumn": 1,
  "ImportDataType": "TwoDimensionStringArray"
}
```

### Response

```json
{
  "Status": "OK",
  "Code": 200
}
```

**HTTP Status Codes**

| Code | Meaning               | Description                                                       |
| ---- | --------------------- | ----------------------------------------------------------------- |
| 200  | OK                    | Filter applied successfully; response contains operation details. |
| 400  | Bad Request           | Missing or invalid parameters (e.g., unsupported file type).      |
| 401  | Unauthorized          | Invalid or missing JWT token.                                     |
| 413  | Payload Too Large     | Uploaded file exceeds size limit.                                 |
| 500  | Internal Server Error | Unexpected server error.                                          |

## How to Use the PostImportData API with SDKs

### PostImportData API Specification

The [OpenAPI Specification](https://reference.aspose.cloud/cells/#/DataProcessing/PostImportData) defines a publicly accessible programming interface that allows you to perform REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using an SDK is the fastest way to integrate this functionality. An SDK abstracts low‑level details so you can focus on your business logic. See the [GitHub repository](https://github.com/aspose-cells-cloud) for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to call Aspose.Cells web services using various SDKs:

{{< tabs tabTotal="3" tabID="4" tabName1="C#" tabName2="PHP" tabName3="Ruby" >}}

{{< tab tabNum="1" >}}

{{< gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Examples-DotNet-CSharp-ImportData-PostImportDataCloudFile-1.cs" >}}

{{< /tab >}}

{{< tab tabNum="2" >}}

{{< gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Examples-PHP-Workbook-PostImportDataCloudFile-2String.php" >}}

{{< /tab >}}

{{< tab tabNum="3" >}}

{{< gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Examples-Ruby-Workbook-post_import_data-.rb" >}}

{{< /tab >}}

{{< /tabs >}}

---
title: "Import 2‑Dimension Double Array into Excel Worksheet"
second_title: "Developer Guide"
linkTitle: "Import 2‑dimension double array"
type: docs
url: /import-a-2d-double-array-into-excel-worksheet/
aliases: [/import-2dimension-double-array-into-excel-worksheet/, /import-2dimension-double-array-into-worksheet/, /import-data/2dimension-double-array/, /import/2dimension-double-array/, /import-a-2D-double-array-into-excel-worksheet/]
keywords: "Import 2‑Dimension Double Array, Excel, Aspose Cells Cloud, REST API, Spreadsheet, Data Import"
description: "Import a 2D double array into Excel using Aspose.Cells Cloud REST API with Import2DimensionDoubleArrayOption."
weight: 100
ArticleTitle: "Import 2D Double Array into Excel Worksheet with Aspose.Cells Cloud REST API"
---
This REST API **imports a two‑dimensional double array** into an Excel worksheet.

The request is an HTTP `POST` with multipart content (see [RFC 2046](http://tools.ietf.org/html/rfc2046#page-17) or [RFC 1341](http://www.w3.org/Protocols/rfc1341/7_2_Multipart.html)). The first part of the multipart body contains the **Import2DimensionDoubleArrayOption** data, and the second part contains the source data file.

## The Post Import Data Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/importdata
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer" target="_blank">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| name | path | String | The file name. |
| importOption | httpbody | Class | Import option. They are include of ImportCSVDataOption, ImportBatchDataOption, ImportPictureOption, ImportStringArrayOption, Import2DimensionStringArrayOption, and so on. |
| folder | query | String | The folder where the file is situated. |
| storageName | query | String | The storage name where the file is situated. |
| region | query | String | The regional settings for workbook. |
| FontsLocation | query | String | Use Custom fonts. |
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

### Error Responses

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | The request completed successfully. |
| 400 | Bad Request | The request is malformed or one or more parameters are invalid. |
| 401 | Unauthorized | Authentication failed, or the JWT token is missing or expired. |
| 404 | Not Found | The requested workbook, worksheet, or resource was not found. |
| 413 | Payload Too Large | The uploaded file exceeds the allowed size limit. |
| 500 | Internal Server Error | The server encountered an unexpected error while processing the request. |

The important parameters are described in the following table:

### Import2DimensionDoubleArrayOption

| Parameter Name           | Type         | Description                                                                                                             |
| ------------------------ | ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **FirstRow**             | `int`        | Row index (1‑based) where the import starts.                                                                            |
| **FirstColumn**          | `int`        | Column index (1‑based) where the import starts.                                                                         |
| **Data**                 | `Double[,]`  | Two‑dimensional array of double values to be imported.                                                                  |
| **DestinationWorksheet** | `string`     | Name of the worksheet that will receive the data.                                                                       |
| **IsInsert**             | `string`     | `"true"` to insert rows, `"false"` to overwrite existing cells.                                                         |
| **ImportDataType**       | `string`     | Type of data being imported (e.g., `IntArray`, `DoubleArray`, `TwoDimensionDoubleArray`, `BatchData`, `csvData`, etc.). |
| **Source**               | `FileSource` | Indicates the data file location when the `BatchData` parameter is null.                                                |

**Example**

```json
{
  "Data": [
    [1.0, 2.9, 3.1],
    [2.0, 2.1, 3.1]
  ],
  "DestinationWorksheet": "Sheet2",
  "FirstRow": 4,
  "FirstColumn": 1,
  "importDataType": "TwoDimensionDoubleArray"
}
```

## How to Use the Post Import Data API with SDKs?

### Post Import Data API Specification

The <a href="https://reference.aspose.cloud/cells/#/DataProcessing/PostImportData" rel="noopener noreferrer">Post Import Data API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="8" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Node.js" tabName6="Python" tabName7="Perl" tabName8="Go" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "ExamplePostImportData.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostImportData.java" >}}
{{</tab>}}
{{<tab tabNum="3" >}}
{{<gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Example_PostImportData.php" >}}
{{</tab>}}
{{<tab tabNum="4" >}}
{{<gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Example_PostImportData.rb" >}}
{{</tab>}}
{{<tab tabNum="5" >}}
{{<gist "aspose-cells-cloud-gists" "e82de2e4189bc27ae92abf73c36b4df0" "Example_PostImportData.ts" >}}
{{</tab>}}
{{<tab tabNum="6" >}}
{{<gist "aspose-cells-cloud-gists" "61e922de11e6e7144db88adcad6501c1" "Example_PostImportData.py" >}}
{{</tab>}}
{{<tab tabNum="7" >}}
{{<gist "aspose-cells-cloud-gists" "f82a3a00251e34ff8766116282c8c9ca" "Example_PostImportData.pl" >}}
{{</tab>}}
{{<tab tabNum="8" >}}
{{<gist "aspose-cells-cloud-gists" "2b824d4e13644368d12682856aa49185" "Example_PostImportData.go" >}}
{{</tab>}}
{{< /tabs >}}

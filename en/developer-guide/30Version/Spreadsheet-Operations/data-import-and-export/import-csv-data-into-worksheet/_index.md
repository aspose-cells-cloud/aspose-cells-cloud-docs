---
title: "Import CSV Data into Excel Worksheet"
second_title: "Developer Guide"
linkTitle: "Import CSV data"
type: docs
url: /import-csv-data-into-excel/
aliases: [/import-CSV-data-into-worksheet/, /import-data/csv-data/, /import/csv-data/, /import-CSV-data-into-excel/]
keywords: "Import CSV data, Excel, Aspose.Cells Cloud, REST API, Spreadsheet, CSV import"
description: "Import CSV data into Excel worksheets via Aspose.Cells Cloud REST API with multipart requests and configurable options."
weight: 19
ArticleTitle: "Import CSV Data into Excel with Aspose.Cells Cloud REST API"
---
This REST API **imports CSV data** into an Excel worksheet.

The request is an HTTP request with multipart content (see [RFC 2046](http://tools.ietf.org/html/rfc2046#page-17) or [RFC 1341](http://www.w3.org/Protocols/rfc1341/7_2_Multipart.html)). The first part of the multipart content contains the `ImportCSVDataOption` data and the second part contains the CSV file.

## The Post Import Data Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/importdata
```

### **Security and Authentication**

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer">JWT token-based authentication</a>.

The important parameters are described in the tables below.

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

### ImportCSVDataOption

| Parameter Name     | Type                       | Description                                                              |
| ------------------ | -------------------------- | ------------------------------------------------------------------------ |
| SeparatorString    | string                     | Character used to separate fields in the CSV file (e.g., `,` or `;`).    |
| ConvertNumericData | string (`true`/`false`)    | Indicates whether numeric strings should be converted to numeric values. |
| FirstRow           | int                        | 1‑based index of the first row where the data will be placed.            |
| FirstColumn        | int                        | 1‑based index of the first column where the data will be placed.         |
| SourceFile         | string                     | Name of the source CSV file to be imported.                              |
| CustomParsers      | List\<CustomParserConfig\> | Collection of custom parser configurations for specific columns.         |

### CustomParserConfig

| Parameter Name | Type   | Description                                                             |
| -------------- | ------ | ----------------------------------------------------------------------- |
| ColumnIndex    | int    | Zero‑based index of the column to which the custom parser applies.      |
| ParseMethod    | string | Parsing method for the column (e.g., `ToString`, `ToDate`, `ToNumber`). |
| CustomStyle    | string | Custom style (e.g., number format) applied to the parsed cells.         |

**Example**

```xml
<ImportCSVDataOption>
    <DestinationWorksheet>Sheet1</DestinationWorksheet>
    <IsInsert>true</IsInsert>
    <ImportDataType>CSVData</ImportDataType>
    <SeparatorString>;</SeparatorString>
    <ConvertNumericData>true</ConvertNumericData>
    <FirstRow>1</FirstRow>
    <FirstColumn>2</FirstColumn>
    <SourceFile>TestImportDataCSV.CSV</SourceFile>
    <CustomParsers>
        <CustomParserConfig>
            <ColumnIndex>0</ColumnIndex>
            <ParseMethod>ToString</ParseMethod>
            <CustomStyle>#</CustomStyle>
        </CustomParserConfig>
    </CustomParsers>
</ImportCSVDataOption>
```

## How to Use the Post Import Data API with SDKs?

### Post Import Data API Specification

The <a href="https://reference.aspose.cloud/cells/#/DataProcessing/PostImportData" rel="noopener noreferrer">Post Import Data API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

The following code example demonstrates how to call the Aspose.Cells web service using the PHP SDK:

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

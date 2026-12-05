---
title: "Import Data Using Storage"
description: "Import structured data (JSON, CSV, IntArray, etc.) into Excel worksheets via Aspose.Cells Cloud REST API. Includes authentication, request examples, HTTP status codes, and SDK usage."
weight: 100
aliases:
  - /import-data-into-excel-worksheet/
  - /import-data-into-worksheet/
  - /import-data-in-excel-worksheet/
  - /import-data/
  - /import/with-using-storage/
linkTitle: "Import data with storage"
url: /import-data-with-using-storage/
type: docs
---
The **PostImportData** API (`POST https://api.aspose.cloud/v3.0/cells/{name}/importdata`) enables you to import structured data—such as CSV, JSON, arrays, or images—directly into an Excel file stored in cloud storage, supporting workflows that avoid local file handling. Aspose.Cells Cloud provides this REST API operation with parameters like `importOption`, `folder`, and `storageName` to control how and where data is inserted, making it suitable for scalable, server-side automation across multiple programming languages via official SDKs.

## The Post Import Data Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/importdata
```

### Security and Authentication

All requests require a valid [JWT token](https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/) in the `Authorization` header:

```http
Authorization: Bearer <your-jwt-token>
```

Ensure the target workbook exists in the specified storage location before importing data.

### Request Parameters

| Parameter Name | Type | Path/Query String/HTTPBody | Description |
|---|---|---|---|
| name | String | Path | The file name. |
| importOption | Class | Body | Import option. They are include of ImportCSVDataOption, ImportBatchDataOption, ImportPictureOption, ImportStringArrayOption, Import2DimensionStringArrayOption, and so on. |
| folder | String | Query | The folder where the file is situated. |
| storageName | String | Query | The storage name where the file is situated. |
| region | String | Query | The regional settings for workbook. |
| FontsLocation | String | Query | Use Custom fonts. |

> **Note**: The `importOption` parameter defines the data format and import behavior. Supported options include:
>
> - `ImportCSVDataOption`
> - `ImportBatchDataOption`
> - `ImportStringArrayOption`
> - `Import2DimensionStringArrayOption`
> - `ImportPictureOption`
> - `ImportIntArrayOption`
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

## How to Use the Post Import Data API with SDKs?

### API Specification

Using an SDK simplifies authentication, request formatting, and error handling. Aspose.Cells Cloud provides official SDKs for:

- [.NET](https://github.com/aspose-cells-cloud/aspose-cells-cloud-dotnet)
- [Java](https://github.com/aspose-cells-cloud/aspose-cells-cloud-java)
- [Python](https://github.com/aspose-cells-cloud/aspose-cells-cloud-python)
- [Node.js](https://github.com/aspose-cells-cloud/aspose-cells-cloud-node)
- [Go](https://github.com/aspose-cells-cloud/aspose-cells-cloud-go)

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.
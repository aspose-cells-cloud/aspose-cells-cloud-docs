---
title: "Aspose.Cells Cloud – Complete List of Paper Size Constants"
second_title: "Developer Guide"
linkTitle: "Paper Size"
type: docs
url: /paper-size/
keywords: "paper size, Aspose.Cells Cloud, REST API, spreadsheet, A4, Letter, ISO, JIS, PRC"
description: "Aspose.Cells Cloud API paper size constants: A4, Letter, ISO, JIS, envelopes with dimensions"
weight: 100
ArticleTitle: "Aspose.Cells Cloud Paper Size Constants – Complete Reference"
---
The **PostPageSetup** API (`POST https://api.aspose.cloud/v3.0/cells/{name}/worksheets/{sheetName}/pagesetup`) does the following: Aspose.Cells Cloud provides robust support for updating page setup in the worksheet, a process known for its intricacy. Aspose.Cells Cloud provides REST API which supports updating page setup in the worksheet and offers SDKs for multiple programming languages. Developers use these constants with the `SetPageSetup` API (or the equivalent SDK method) to define the page dimensions of a worksheet.

## The Post Page Setup Web API

```http
POST https://api.aspose.cloud/v3.0/cells/{name}/worksheets/{sheetName}/pagesetup
```

### Security and Authentication

The Aspose.Cells Cloud APIs are secure and require <a href="https://docs.aspose.cloud/total/getting-started/rest-api-overview/authenticating-api-requests/" rel="noopener noreferrer" target="_blank">JWT token-based authentication</a>.

### Request Parameters

| Parameter Name | In | Type | Description |
|---|---|---|---|
| name | path | String | The file name. |
| sheetName | path | String | The worksheet name. |
| pageSetup | httpbody | Class | PageSetup Page Setup description. |
| folder | query | String | The folder where the file is situated. |
| storageName | query | String | The storage name where the file is situated. |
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

## **Paper Size Values**

Developers use these constants with the `SetPageSetup` API (or the equivalent SDK method) to define the page dimensions of a worksheet. The table below lists every supported paper‑size value together with its physical dimensions.

<caption>Supported paper‑size constants for Aspose.Cells Cloud</caption>

| Name                               | Description                                                                                                     |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| PaperLetter                        | Letter (8½ in × 11 in)                                                                                          |
| PaperLetterSmall                   | Letter Small (8½ in × 11 in) – same as Letter                                                                   |
| PaperTabloid                       | Tabloid (11 in × 17 in)                                                                                         |
| PaperLedger                        | Ledger (17 in × 11 in)                                                                                          |
| PaperLegal                         | Legal (8½ in × 14 in)                                                                                           |
| PaperStatement                     | Statement (5½ in × 8½ in)                                                                                       |
| PaperExecutive                     | Executive (7¼ in × 10½ in)                                                                                      |
| PaperA3                            | A3 (297 mm × 420 mm)                                                                                            |
| PaperA4                            | A4 (210 mm × 297 mm)                                                                                            |
| PaperA4Small                       | A4 Small (210 mm × 297 mm) – same as A4                                                                         |
| PaperA5                            | A5 (148 mm × 210 mm)                                                                                            |
| PaperB4                            | JIS B4 (257 mm × 364 mm)                                                                                        |
| PaperB5                            | JIS B5 (182 mm × 257 mm)                                                                                        |
| PaperFolio                         | Folio (8½ in × 13 in)                                                                                           |
| PaperQuarto                        | Quarto (215 mm × 275 mm)                                                                                        |
| Paper10x14                         | 10 in × 14 in                                                                                                   |
| Paper11x17                         | 11 in × 17 in                                                                                                   |
| PaperNote                          | Note (8½ in × 11 in)                                                                                            |
| PaperEnvelope9                     | Envelope #9 (3 7/8 in × 8 7/8 in)                                                                               |
| PaperEnvelope10                    | Envelope #10 (4 1/8 in × 9½ in)                                                                                 |
| PaperEnvelope11                    | Envelope #11 (4½ in × 10 3/8 in)                                                                                |
| PaperEnvelope12                    | Envelope #12 (4½ in × 11 in)                                                                                    |
| PaperEnvelope14                    | Envelope #14 (5 in × 11½ in)                                                                                    |
| PaperCSheet                        | C size sheet                                                                                                    |
| PaperDSheet                        | D size sheet                                                                                                    |
| PaperESheet                        | E size sheet                                                                                                    |
| PaperEnvelopeDL                    | Envelope DL (110 mm × 220 mm)                                                                                   |
| PaperEnvelopeC5                    | Envelope C5 (162 mm × 229 mm)                                                                                   |
| PaperEnvelopeC3                    | Envelope C3 (324 mm × 458 mm)                                                                                   |
| PaperEnvelopeC4                    | Envelope C4 (229 mm × 324 mm)                                                                                   |
| PaperEnvelopeC6                    | Envelope C6 (114 mm × 162 mm)                                                                                   |
| PaperEnvelopeC65                   | Envelope C65 (114 mm × 229 mm)                                                                                  |
| PaperEnvelopeB4                    | Envelope B4 (250 mm × 353 mm)                                                                                   |
| PaperEnvelopeB5                    | Envelope B5 (176 mm × 250 mm)                                                                                   |
| PaperEnvelopeB6                    | Envelope B6 (176 mm × 125 mm)                                                                                   |
| PaperEnvelopeItaly                 | Envelope Italy (110 mm × 230 mm)                                                                                |
| PaperEnvelopeMonarch               | Envelope Monarch (3 7/8 in × 7 ½ in)                                                                            |
| PaperEnvelopePersonal              | Envelope (3 5/8 in × 6 ½ in)                                                                                    |
| PaperFanfoldUS                     | U.S. Standard Fanfold (14 7/8 in × 11 in)                                                                       |
| PaperFanfoldStdGerman              | German Standard Fanfold (8½ in × 12 in)                                                                         |
| PaperFanfoldLegalGerman            | German Legal Fanfold (8½ in × 13 in)                                                                            |
| PaperISOB4                         | B4 (ISO) 250 mm × 353 mm                                                                                        |
| PaperJapanesePostcard              | Japanese Postcard (100 mm × 148 mm)                                                                             |
| Paper9x11                          | 9 in × 11 in                                                                                                    |
| Paper10x11                         | 10 in × 11 in                                                                                                   |
| Paper15x11                         | 15 in × 11 in                                                                                                   |
| PaperEnvelopeInvite                | Envelope Invite (220 mm × 220 mm)                                                                               |
| PaperLetterExtra                   | US Letter Extra (9¼ in × 12 in)                                                                                 |
| PaperLegalExtra                    | US Legal Extra (9¼ in × 15 in)                                                                                  |
| PaperTabloidExtra                  | US Tabloid Extra (11.69 in × 18 in)                                                                             |
| PaperA4Extra                       | A4 Extra (9.27 in × 12.69 in)                                                                                   |
| PaperLetterTransverse              | Letter Transverse (8¼ in × 11 in)                                                                               |
| PaperA4Transverse                  | A4 Transverse (210 mm × 297 mm)                                                                                 |
| PaperLetterExtraTransverse         | Letter Extra Transverse (9¼ in × 12 in)                                                                         |
| PaperSuperA                        | SuperA / SuperA / A4 (227 mm × 356 mm)                                                                          |
| PaperSuperB                        | SuperB / SuperB / A3 (305 mm × 487 mm)                                                                          |
| PaperLetterPlus                    | US Letter Plus (8.5 in × 12.69 in)                                                                              |
| PaperA4Plus                        | A4 Plus (210 mm × 330 mm)                                                                                       |
| PaperA5Transverse                  | A5 Transverse (148 mm × 210 mm)                                                                                 |
| PaperJISB5Transverse               | B5 (JIS) Transverse (182 mm × 257 mm)                                                                           |
| PaperA3Extra                       | A3 Extra (322 mm × 445 mm)                                                                                      |
| PaperA5Extra                       | A5 Extra (174 mm × 235 mm)                                                                                      |
| PaperISOB5Extra                    | B5 (ISO) Extra (201 mm × 276 mm)                                                                                |
| PaperA2                            | A2 (420 mm × 594 mm)                                                                                            |
| PaperA3Transverse                  | A3 Transverse (297 mm × 420 mm)                                                                                 |
| PaperA3ExtraTransverse             | A3 Extra Transverse (322 mm × 445 mm)                                                                           |
| PaperJapaneseDoublePostcard        | Japanese Double Postcard (200 mm × 148 mm)                                                                      |
| PaperA6                            | A6 (105 mm × 148 mm)                                                                                            |
| PaperJapaneseEnvelopeKaku2         | Japanese Envelope Kaku #2 (100 mm × 148 mm)                                                                     |
| PaperJapaneseEnvelopeKaku3         | Japanese Envelope Kaku #3 (120 mm × 235 mm)                                                                     |
| PaperJapaneseEnvelopeChou3         | Japanese Envelope Chou #3 (120 mm × 235 mm)                                                                     |
| PaperJapaneseEnvelopeChou4         | Japanese Envelope Chou #4 (120 mm × 235 mm)                                                                     |
| PaperLetterRotated                 | 11 in × 8.5 in                                                                                                  |
| PaperA3Rotated                     | 420 mm × 297 mm                                                                                                 |
| PaperA4Rotated                     | 297 mm × 210 mm                                                                                                 |
| PaperA5Rotated                     | 210 mm × 148 mm                                                                                                 |
| PaperJISB4Rotated                  | B4 (JIS) Rotated (364 mm × 257 mm)                                                                              |
| PaperJISB5Rotated                  | B5 (JIS) Rotated (257 mm × 182 mm)                                                                              |
| PaperJapanesePostcardRotated       | Japanese Postcard Rotated (148 mm × 100 mm)                                                                     |
| PaperJapaneseDoublePostcardRotated | Double Japanese Postcard Rotated (148 mm × 200 mm)                                                              |
| PaperA6Rotated                     | A6 Rotated (148 mm × 105 mm)                                                                                    |
| PaperJapaneseEnvelopeKaku2Rotated  | Japanese Envelope Kaku #2 Rotated (148 mm × 100 mm)                                                             |
| PaperJapaneseEnvelopeKaku3Rotated  | Japanese Envelope Kaku #3 Rotated (235 mm × 120 mm)                                                             |
| PaperJapaneseEnvelopeChou3Rotated  | Japanese Envelope Chou #3 Rotated (235 mm × 120 mm)                                                             |
| PaperJapaneseEnvelopeChou4Rotated  | Japanese Envelope Chou #4 Rotated (235 mm × 120 mm)                                                             |
| PaperJISB6                         | B6 (JIS) 128 mm × 182 mm                                                                                        |
| PaperJISB6Rotated                  | B6 (JIS) Rotated (182 mm × 128 mm)                                                                              |
| Paper12x11                         | 12 in × 11 in                                                                                                   |
| PaperJapaneseEnvelopeYou4          | Japanese Envelope You #4 (100 mm × 148 mm)                                                                      |
| PaperJapaneseEnvelopeYou4Rotated   | Japanese Envelope You #4 Rotated (148 mm × 100 mm)                                                              |
| PaperPRC16K                        | PRC 16K (146 mm × 215 mm)                                                                                       |
| PaperPRC32K                        | PRC 32K (97 mm × 151 mm)                                                                                        |
| PaperPRCEnvelope1                  | PRC Envelope #1 (102 mm × 165 mm)                                                                               |
| PaperPRCEnvelope2                  | PRC Envelope #2 (102 mm × 176 mm)                                                                               |
| PaperPRCEnvelope3                  | PRC Envelope #3 (125 mm × 176 mm)                                                                               |
| PaperPRCEnvelope4                  | PRC Envelope #4 (110 mm × 208 mm)                                                                               |
| PaperPRCEnvelope5                  | PRC Envelope #5 (110 mm × 220 mm)                                                                               |
| PaperPRCEnvelope6                  | PRC Envelope #6 (120 mm × 230 mm)                                                                               |
| PaperPRCEnvelope7                  | PRC Envelope #7 (160 mm × 230 mm)                                                                               |
| PaperPRCEnvelope8                  | PRC Envelope #8 (120 mm × 309 mm)                                                                               |
| PaperPRCEnvelope9                  | PRC Envelope #9 (229 mm × 324 mm)                                                                               |
| PaperPRCEnvelope10                 | PRC Envelope #10 (324 mm × 458 mm)                                                                              |
| PaperPRC16KRotated                 | PRC 16K Rotated                                                                                                 |
| PaperPRC32KRotated                 | PRC 32K Rotated                                                                                                 |
| PaperPRCBig32KRotated              | PRC 32K (Big) Rotated                                                                                           |
| PaperPRCEnvelope1Rotated           | PRC Envelope #1 Rotated (165 mm × 102 mm)                                                                       |
| PaperPRCEnvelope2Rotated           | PRC Envelope #2 Rotated (176 mm × 102 mm)                                                                       |
| PaperPRCEnvelope3Rotated           | PRC Envelope #3 Rotated (176 mm × 125 mm)                                                                       |
| PaperPRCEnvelope4Rotated           | PRC Envelope #4 Rotated (208 mm × 110 mm)                                                                       |
| PaperPRCEnvelope5Rotated           | PRC Envelope #5 Rotated (220 mm × 110 mm)                                                                       |
| PaperPRCEnvelope6Rotated           | PRC Envelope #6 Rotated (230 mm × 120 mm)                                                                       |
| PaperPRCEnvelope7Rotated           | PRC Envelope #7 Rotated (230 mm × 160 mm)                                                                       |
| PaperPRCEnvelope8Rotated           | PRC Envelope #8 Rotated (309 mm × 120 mm)                                                                       |
| PaperPRCEnvelope9Rotated           | PRC Envelope #9 Rotated (324 mm × 229 mm)                                                                       |
| PaperPRCEnvelope10Rotated          | PRC Envelope #10 Rotated (458 mm × 324 mm)                                                                      |
| PaperB3                            | Usual B3 (13.9 in × 19.7 in)                                                                                    |
| PaperBusinessCard                  | Business Card (90 mm × 55 mm)                                                                                   |
| PaperThermal                       | Thermal (3 in × 11 in)                                                                                          |
| Custom                             | Represents a custom paper size. Use the `Custom` enum together with explicit width and height values in points. |

### How to set a paper size with the Aspose.Cells Cloud REST API

```bash
curl -X PUT "https://api.aspose.cloud/v3.0/cells/Workbook/worksheets/Sheet1/pageSetup" \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{"PaperSize":"PaperA4"}'
```

**Request Details**

- **Method:** `PUT`
- **Endpoint:** `/cells/Workbook/worksheets/{sheetName}/pageSetup`
- **Path Parameters:** `sheetName` – name of the worksheet (string, required).
- **Request Body:** JSON object containing the `PaperSize` property. The value must be one of the constants listed in the table above, e.g., `"PaperA4"`.

**Responses**

- `200 OK` – Page setup updated successfully.
- `400 Bad Request` – Invalid `PaperSize` value.
- `401 Unauthorized` – Authentication failed or missing token.
- `404 Not Found` – Specified worksheet does not exist.

**Example SDK (C#)**

```csharp
var api = new CellsApi("client_id", "client_secret");
var request = new PageSetup { PaperSize = PaperSizeEnum.PaperA4 };
api.PutWorksheetPageSetup("Book1.xlsx", "Sheet1", request);
```

## How to Use the Post Page Setup API with SDKs?

### Post Page Setup API Specification

The <a href="https://reference.aspose.cloud/cells/#/PageSetup/PostPageSetup" rel="noopener noreferrer">Post Page Setup API Specification</a> defines a publicly accessible programming interface and enables you to carry out REST interactions directly from a web browser.

### Use Aspose.Cells Cloud SDKs

Using the SDK is the fastest way to develop, as it abstracts away the low‑level details, allowing you to use the API with short code.  
Please check out the <a href="https://github.com/aspose-cells-cloud" rel="noopener noreferrer">GitHub repository</a> for a complete list of Aspose.Cells Cloud SDKs.

The following code examples demonstrate how to make calls to Aspose.Cells web services using various SDKs:

{{<tabs tabTotal="8" tabID="1" tabName1="C#" tabName2="Java" tabName3="PHP" tabName4="Ruby" tabName5="Node.js" tabName6="Python" tabName7="Perl" tabName8="Go" >}}
{{<tab tabNum="1" >}}
{{<gist "aspose-cells-cloud-gists" "8a5b324fdf3e574dbd747c1a1e24b05d" "Example_PostPageSetup.cs" >}}
{{</tab>}}
{{<tab tabNum="2" >}}
{{<gist "aspose-cells-cloud-gists" "c59aa5c02f735466a5e34751cee73f5f" "Example_PostPageSetup.java" >}}
{{</tab>}}
{{<tab tabNum="3" >}}
{{<gist "aspose-cells-cloud-gists" "84283c8ba766ed815f47e6dfb0891152" "Example_PostPageSetup.php" >}}
{{</tab>}}
{{<tab tabNum="4" >}}
{{<gist "aspose-cells-cloud-gists" "36ed8b8727561b92692939513d365fca" "Example_PostPageSetup.rb" >}}
{{</tab>}}
{{<tab tabNum="5" >}}
{{<gist "aspose-cells-cloud-gists" "e82de2e4189bc27ae92abf73c36b4df0" "Example_PostPageSetup.ts" >}}
{{</tab>}}
{{<tab tabNum="6" >}}
{{<gist "aspose-cells-cloud-gists" "61e922de11e6e7144db88adcad6501c1" "Example_PostPageSetup.py" >}}
{{</tab>}}
{{<tab tabNum="7" >}}
{{<gist "aspose-cells-cloud-gists" "f82a3a00251e34ff8766116282c8c9ca" "Example_PostPageSetup.pl" >}}
{{</tab>}}
{{<tab tabNum="8" >}}
{{<gist "aspose-cells-cloud-gists" "2b824d4e13644368d12682856aa49185" "Example_PostPageSetup.go" >}}
{{</tab>}}
{{< /tabs >}}

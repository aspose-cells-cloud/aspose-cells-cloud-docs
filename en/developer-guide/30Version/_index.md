---
title: "Aspose.Cells Cloud 3.0 Developer Guide"
ArticleTitle: "Aspose.Cells Cloud 3.0 REST API Developer Guide – Excel Workbook Creation, Conversion & Styling"
second_title: "Developer Guide"
type: docs
url: /developer-guide-3.0/
aliases: [/developer-guide/v3.0/, /developer-guide-v3.0/]
keywords: "Aspose.Cells Cloud, Excel REST API, workbook conversion, chart API, data import, export, PDF, CSV, JSON, developer guide"
description: "Learn how to use Aspose.Cells Cloud 3.0 REST APIs for Excel workbook creation, conversion, styling, charts, tables, and more. Includes code samples and best‑practice tips."
weight: 150
linkTitle: "Aspose.Cells Cloud 3.0 Developer Guide"
---

## Working with Aspose.Cells Cloud REST APIs

The **Aspose.Cells Cloud 3.0 Developer Guide** provides a concise, searchable overview of the most‑used REST API operations for Excel workbooks and worksheets. It is intended for developers who need to create, modify, convert, and manipulate Excel files programmatically. Use the sections below to locate the operation you require; each link leads to a detailed page with request syntax, parameters, and examples. This hub page centralizes the **Aspose.Cells Cloud REST API** reference, making it easier to find workbook‑related endpoints, chart handling, data import, and export functions.

**Prerequisites:** Before using the APIs, ensure you have a valid Aspose Cloud account, an API key and secret, and the appropriate SDKs installed for your development environment.

### Table of Contents

- [File Operations](#file-operations)
- [Home (Cell Formatting & Row/Column Management)](#home-cell-formatting--rowcolumn-management)
- [Insert (Charts, Tables & OLE Objects)](#insert-charts-tables--ole-objects)
- [Page Layout (Page Breaks & Setup)](#page-layout-page-breaks--setup)
- [Formulas (Calculate & Names)](#formulas-calculate--names)
- [Data (Outline, Filter & Import)](#data-outline-filter--import)
- [Review (Comments & Protection)](#review-comments--protection)
- [View (Window & Zoom Controls)](#view-window--zoom-controls)

### Quick API Summary

| API Group              | Sample Endpoint                                        | Primary Action                                       |
| ---------------------- | ------------------------------------------------------ | ---------------------------------------------------- |
| **Create Workbook**    | `POST /cells/workbook`                                 | Create a new empty Excel workbook                    |
| **Convert Workbook**   | `PUT /cells/workbook/convert`                          | Convert an Excel file to PDF, CSV, JSON, etc.        |
| **Add Chart**          | `POST /cells/worksheets/{sheetName}/charts`            | Insert a new chart into a worksheet                  |
| **Manage Tables**      | `PUT /cells/worksheets/{sheetName}/tables/{tableName}` | Update or delete a list object (table)               |
| **Import Data**        | `POST /cells/worksheets/{sheetName}/import`            | Import CSV, JSON, images, or arrays into a worksheet |
| **Calculate Formulas** | `POST /cells/workbook/calculate`                       | Recalculate all formulas in a workbook               |
| **Apply Filters**      | `POST /cells/worksheets/{sheetName}/filters`           | Add or remove AutoFilter criteria                    |
| **Protect Workbook**   | `POST /cells/workbook/protect`                         | Apply password protection to a workbook              |

These high‑frequency operations cover the core functionality of the **Aspose.Cells Cloud Excel REST API** and link directly to detailed documentation pages.

You can download a PDF version of the Quick API Summary table for offline reference.

{{< tabs tabTotal="8" tabID="1" tabName1="File" tabName2="Home" tabName3="Insert" tabName4="Page Layout" tabName5="Formulas" tabName6="Data" tabName7="Review" tabName8="View" >}}
{{< tab tabNum="1" >}}

<div class="row">
    <div class="col-md-6">
        <p>Workbook: New, Convert, Save As</p>
        <ul>
            <li><a href="/cells/create-an-empty-excel-workbook/" title="Create an empty Excel workbook via API" rel="noopener">Create an empty Excel workbook.</a></li>
            <li><a href="/cells/create-excel-workbook-from-a-template-file/" title="Create a workbook from a template file" rel="noopener">Create an Excel workbook from a template file.</a></li>
            <li><a href="/cells/create-excel-workbook-from-a-smartmarker-template/" title="Create a workbook from a SmartMarker template" rel="noopener">Create an Excel workbook from a SmartMarker template.</a></li>
            <li><a href="/cells/convert/" title="Convert an Excel workbook to another format" rel="noopener">Convert an Excel workbook to different file formats.</a></li>
            <li><a href="/cells/saveas-other-formats/" title="Save an Excel workbook as another format" rel="noopener">Save an Excel workbook as different file formats.</a></li>
        </ul>
        <p>Search, Replace</p>
        <ul>
            <li><a href="/cells/search/" title="Search text in Excel files" rel="noopener">Search text from Excel files.</a></li>
            <li><a href="/cells/replace/" title="Replace values in Excel files" rel="noopener">Replace old values with new values in Excel files.</a></li>
        </ul>
        <p>Compress</p>
        <ul>
            <li><a href="/cells/compress/" title="Compress Excel files" rel="noopener">Compress Excel files.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Workbook: Merge, Split</p>
        <ul>
            <li><a href="/cells/merge-spreadsheets/" title="Merge multiple Excel workbooks" rel="noopener">Merge Excel workbooks.</a></li>
            <li><a href="/cells/split-spreadsheet/" title="Split an Excel workbook into separate files" rel="noopener">Split Excel workbooks.</a></li>
        </ul>
        <p>Watermarks</p>
        <ul>
            <li><a href="/cells/add-background-in-workbook/" title="Add a background image to a workbook" rel="noopener">Add background to a workbook.</a></li>
            <li><a href="/cells/delete-background-in-workbook/" title="Delete a workbook background image" rel="noopener">Delete background from a workbook.</a></li>
            <li><a href="/cells/set-background-or-watermark-for-excel-worksheet/" title="Set a background or watermark on a worksheet" rel="noopener">Set background or watermark on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-background-or-watermark-of-excel-worksheet/" title="Delete a worksheet background or watermark" rel="noopener">Delete background or watermark from an Excel worksheet.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="2" >}}
<div class="row">
    <div class="col-md-6">
        <p>Cell fonts, styles, conditional formatting, and values</p>
        <ul>
            <li><a href="/cells/get-cell-style-from-a-worksheet/" title="Retrieve a cell style from a worksheet" rel="noopener">Get cell style from an Excel worksheet.</a></li>
            <li><a href="/cells/update-multiple-cells-style/" title="Update styles of multiple cells" rel="noopener">Update multiple cells' style on an Excel worksheet.</a></li>
            <li><a href="/cells/change-cell-style-in-excel-worksheet/" title="Change a single cell's style" rel="noopener">Update cell style on an Excel worksheet.</a></li>
            <li><a href="/cells/apply-rich-text-formatting-to-a-cell/" title="Apply rich‑text formatting to a cell" rel="noopener">Set rich text formatting for a cell in an Excel worksheet.</a></li>
            <li><a href="/cells/clear-contents-and-styles-of-cells-in-excel-worksheet/" title="Clear cell contents and styles" rel="noopener">Clear contents and styles of cells on an Excel worksheet.</a></li>
            <li><a href="/cells/working-with-conditional-formatting/" title="Manage conditional formatting rules" rel="noopener">Add, delete, and update conditional formatting on an Excel worksheet.</a></li>
            <li><a href="/cells/set-value-of-a-cell-in-a-worksheet/" title="Set the value of a cell" rel="noopener">Set value of a cell on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Row/Column: Insert, Delete, Copy, Hide, and Auto‑Fit</p>
        <ul>
            <li><a href="/cells/add-an-empty-row-in-a-worksheet/" title="Insert an empty row into a worksheet" rel="noopener">Add an empty row on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-row-from-a-worksheet/" title="Delete a row from a worksheet" rel="noopener">Delete a row from an Excel worksheet.</a></li>
            <li><a href="/cells/copy-rows-in-excel-worksheet/" title="Copy rows within a worksheet" rel="noopener">Copy rows on an Excel worksheet.</a></li>
            <li><a href="/cells/hide-rows-in-excel-worksheet/" title="Hide rows in a worksheet" rel="noopener">Hide rows on an Excel worksheet.</a></li>
            <li><a href="/cells/auto-fit-rows-in-excel-workbooks/" title="Auto‑fit rows in a workbook" rel="noopener">Auto‑fit rows on an Excel workbook.</a></li>
            <li><a href="/cells/columns/add/" title="Insert an empty column into a worksheet" rel="noopener">Add an empty column on an Excel worksheet.</a></li>
            <li><a href="/cells/columns/delete/" title="Delete a column from a worksheet" rel="noopener">Delete a column from an Excel worksheet.</a></li>
            <li><a href="/cells/columns/copy/" title="Copy columns within a worksheet" rel="noopener">Copy columns on an Excel worksheet.</a></li>
            <li><a href="/cells/columns/hide/" title="Hide columns in a worksheet" rel="noopener">Hide columns on an Excel worksheet.</a></li>
            <li><a href="/cells/columns/autofit/" title="Auto‑fit columns in a workbook" rel="noopener">Auto‑fit columns on an Excel workbook.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="3" >}}
<div class="row">
    <div class="col-md-6">
        <p>Chart</p>
        <ul>
            <li><a href="/cells/add-a-chart-in-a-worksheet/" title="Add a chart to a worksheet" rel="noopener">Add a chart on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-a-chart-from-a-worksheet/" title="Delete a chart from a worksheet" rel="noopener">Delete a chart on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-all-charts-from-a-worksheet/" title="Delete all charts from a worksheet" rel="noopener">Delete all charts on an Excel worksheet.</a></li>
            <li><a href="/cells/convert-chart-to-image/" title="Convert a chart to an image file" rel="noopener">Convert a chart to an image.</a></li>
            <li><a href="/cells/hide-chart-legend-in-a-worksheet/" title="Hide a chart legend" rel="noopener">Hide chart legend on an Excel worksheet.</a></li>
            <li><a href="/cells/update-chart-title-in-excel-worksheet/" title="Update a chart title" rel="noopener">Update chart title on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-chart-title-in-a-worksheet/" title="Delete a chart title" rel="noopener">Delete chart title in a worksheet.</a></li>
        </ul>
        <p>Table</p>
        <ul>
            <li><a href="/cells/add-a-list-object-or-table-inside-the-worksheet/" title="Add a table (list object) to a worksheet" rel="noopener">Add a list object on an Excel worksheet.</a></li>
            <li><a href="/cells/update-a-list-object-or-table-inside-the-worksheet/" title="Update a table in a worksheet" rel="noopener">Update a list object on an Excel worksheet.</a></li>
            <li><a href="/cells/convert-list-object-or-table-to-range/" title="Convert a table to a range" rel="noopener">Convert a list object to a range.</a></li>
            <li><a href="/cells/list-objects/sort-data/" title="Sort data within a table" rel="noopener">Sort table data.</a></li>
        </ul>
        <p>OleObject</p>
        <ul>
            <li><a href="/cells/add-oleobject-to-excel-worksheet/" title="Add an OLE object to a worksheet" rel="noopener">Add OLE object on an Excel worksheet.</a></li>
            <li><a href="/cells/update-a-specific-oleobject-from-excel-worksheet/" title="Update a specific OLE object" rel="noopener">Update a specific OLE object on an Excel worksheet.</a></li>
            <li><a href="/cells/convert-oleobject-to-image/" title="Convert an OLE object to an image" rel="noopener">Convert OLE object to image.</a></li>
            <li><a href="/cells/delete-all-oleobjects-from-excel-worksheet/" title="Delete all OLE objects from a worksheet" rel="noopener">Delete all OLE objects on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-a-specific-oleobject-from-excel-worksheet/" title="Delete a specific OLE object" rel="noopener">Delete a specific OLE object on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Shape</p>
        <ul>
            <li><a href="/cells/add-a-shape-inside-the-worksheet/" title="Add a shape to a worksheet" rel="noopener">Add a shape on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-all-shapes-inside-the-worksheet/" title="Delete all shapes from a worksheet" rel="noopener">Delete all shapes on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-a-shape-by-index-inside-the-worksheet/" title="Delete a shape by its index" rel="noopener">Delete a shape by index on an Excel worksheet.</a></li>
        </ul>
        <p>Pivot Table</p>
        <ul>
            <li><a href="/cells/add-a-pivot-table-in-a-worksheet/" title="Add a pivot table to a worksheet" rel="noopener">Add a pivot table on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-worksheet-pivot-tables/" title="Delete all pivot tables from a worksheet" rel="noopener">Delete all pivot tables on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-worksheet-pivot-table-by-index/" title="Delete a pivot table by its index" rel="noopener">Delete a pivot table by index on an Excel worksheet.</a></li>
            <li><a href="/cells/update-cell-style-for-pivot-table/" title="Update cell style in a pivot table" rel="noopener">Update cell style of a pivot table on an Excel worksheet.</a></li>
            <li><a href="/cells/update-style-for-pivot-table/" title="Update the overall style of a pivot table" rel="noopener">Update style of a pivot table on an Excel worksheet.</a></li>
            <li><a href="/cells/working-with-pivot-filters/" title="Work with pivot table filters" rel="noopener">Work with pivot filters on an Excel worksheet.</a></li>
            <li><a href="/cells/hide-pivot-field-item/" title="Hide a pivot field item" rel="noopener">Hide pivot field items on an Excel worksheet.</a></li>
            <li><a href="/cells/move-pivot-table/" title="Move a pivot table within a worksheet" rel="noopener">Move a pivot table on an Excel worksheet.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="4" >}}
<div class="row">
    <div class="col-md-6">
        <p>Page Break</p>
        <ul>
            <li><a href="/cells/insert-horizontal-page-break-inside-worksheet/" title="Insert a horizontal page break" rel="noopener">Insert a horizontal page break on an Excel worksheet.</a></li>
            <li><a href="/cells/insert-vertical-page-break-inside-worksheet/" title="Insert a vertical page break" rel="noopener">Insert a vertical page break on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-horizontal-page-break-inside-worksheet/" title="Delete a horizontal page break" rel="noopener">Delete a horizontal page break on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-vertical-page-break-inside-worksheet/" title="Delete a vertical page break" rel="noopener">Delete a vertical page break on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Page Setup</p>
        <ul>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="5" >}}
<div class="row">
    <div class="col-md-6">
        <p>Calculate</p>
        <ul>
            <li><a href="/cells/calculate-all-formulas-in-a-workbook/" title="Calculate all formulas in a workbook" rel="noopener">Calculate all formulas on an Excel workbook.</a></li>
            <li><a href="/cells/calculate-cells-formula/" title="Calculate a specific cell's formula" rel="noopener">Calculate cell formulas on an Excel workbook.</a></li>
            <li><a href="/cells/calculate-formula-in-a-worksheet/" title="Calculate a formula in a worksheet" rel="noopener">Calculate a formula on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Name</p>
        <ul>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="6" >}}
<div class="row">
    <div class="col-md-6">
        <p>Outline</p>
        <ul>
            <li><a href="/cells/group-rows-in-excel-worksheet/" title="Group rows in a worksheet" rel="noopener">Group rows on an Excel worksheet.</a></li>
            <li><a href="/cells/ungroup-rows-in-excel-worksheet/" title="Ungroup rows in a worksheet" rel="noopener">Ungroup rows on an Excel worksheet.</a></li>
        </ul>
        <p>Filter</p>
        <ul>
            <li><a href="/cells/add-a-filter-for-a-filter-column/" title="Add a filter to a column" rel="noopener">Add a filter for a column on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-a-filter-for-a-filter-column/" title="Delete a column filter" rel="noopener">Delete a filter for a column on an Excel worksheet.</a></li>
            <li><a href="/cells/remove-a-date-filter/" title="Remove a date filter" rel="noopener">Remove a date filter on an Excel worksheet.</a></li>
            <li><a href="/cells/add-an-icon-filter/" title="Add an icon filter" rel="noopener">Add an icon filter on an Excel worksheet.</a></li>
            <li><a href="/cells/add-date-filter-in-a-worksheet/" title="Add a date filter" rel="noopener">Add a date filter in an Excel worksheet.</a></li>
            <li><a href="/cells/autofilter/" title="Filter data using AutoFilter" rel="noopener">Filter data using an AutoFilter on an Excel worksheet.</a></li>
            <li><a href="/cells/filter-the-top-10-items-in-the-list/" title="Filter the top 10 items" rel="noopener">Filter the top 10 items in the list on an Excel worksheet.</a></li>
            <li><a href="/cells/match-all-blank-cells-in-the-list/" title="Match all blank cells" rel="noopener">Match all blank cells in the list on an Excel worksheet.</a></li>
        </ul>
        <p>Sort</p>
        <ul>
            <li><a href="/cells/sort-worksheet-data/" title="Sort worksheet data" rel="noopener">Sort data on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Import Data</p>
        <ul>
            <li><a href="/cells/import-data-into-spreadsheet/" title="Import data into Excel files" rel="noopener">Import data into Excel files.</a></li>
            <li><a href="/cells/import-CSV-data-into-excel/" title="Import CSV data into a worksheet" rel="noopener">Import CSV data into an Excel worksheet.</a></li>
            <li><a href="/cells/import/picture/" title="Import a picture into a worksheet" rel="noopener">Import a picture into an Excel worksheet.</a></li>
            <li><a href="/cells/import/double-array/" title="Import a double array into a worksheet" rel="noopener">Import a double array into an Excel worksheet.</a></li>
            <li><a href="/cells/import/integer-array/" title="Import an integer array into a worksheet" rel="noopener">Import an integer array into an Excel worksheet.</a></li>
            <li><a href="/cells/import/string-array/" title="Import a string array into a worksheet" rel="noopener">Import a string array into an Excel worksheet.</a></li>
            <li><a href="/cells/import/with-using-storage/" title="Import data using storage" rel="noopener">Import data into an Excel worksheet using storage.</a></li>
            <li><a href="/cells/import/without-using-storage/" title="Import data without using storage" rel="noopener">Import data into an Excel worksheet without using storage.</a></li>
        </ul>
        <p>Assembly</p>
        <ul>
            <li><a href="/cells/assembly/" title="Assemble data in Excel files" rel="noopener">Assemble data in Excel files.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="7" >}}
<div class="row">
    <div class="col-md-6">
        <p>Comments</p>
        <ul>
            <li><a href="/cells/add-a-comment-to-a-cell-in-a-worksheet/" title="Add a comment to a cell" rel="noopener">Add a comment to a cell on an Excel worksheet.</a></li>
            <li><a href="/cells/update-a-comment-in-excel-workbook/" title="Update a cell comment" rel="noopener">Update a comment on an Excel worksheet.</a></li>
            <li><a href="/cells/delete-all-comments-in-a-worksheet/" title="Delete all comments in a worksheet" rel="noopener">Delete all comments on an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Changes</p>
        <ul>
            <li><a href="/cells/protect-excel-workbooks/" title="Protect an Excel workbook" rel="noopener">Protect an Excel workbook.</a></li>
            <li><a href="/cells/unprotect-excel-workbooks/" title="Unprotect an Excel workbook" rel="noopener">Unprotect an Excel workbook.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}
{{< tab tabNum="8" >}}
<div class="row">
    <div class="col-md-6">
        <p>Windows</p>
        <ul>
            <li><a href="/cells/freeze-panes-in-excel-worksheet/" title="Freeze panes in a worksheet" rel="noopener">Freeze panes on an Excel worksheet.</a></li>
            <li><a href="/cells/unfreeze-panes-in-excel-worksheet/" title="Unfreeze panes in a worksheet" rel="noopener">Unfreeze panes on an Excel worksheet.</a></li>
            <li><a href="/cells/hide-excel-worksheets/" title="Hide a worksheet" rel="noopener">Hide an Excel worksheet.</a></li>
            <li><a href="/cells/unhide-excel-worksheets/" title="Unhide a worksheet" rel="noopener">Unhide an Excel worksheet.</a></li>
        </ul>
    </div>
    <div class="col-md-6">
        <p>Zoom</p>
        <ul>
            <li><a href="/cells/set-zoom-in-excel-worksheet/" title="Set worksheet zoom level" rel="noopener">Set zoom on an Excel worksheet.</a></li>
        </ul>
    </div>
</div>
{{< /tab >}}

{{< /tabs >}}

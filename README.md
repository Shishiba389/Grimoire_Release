# GRIMOIRE

**GRIMOIRE** is a Windows desktop toolkit for product data, product image review, EAN-based file organization, and packshot workflows. It combines a React interface, a local FastAPI backend, and a WebView2 desktop shell into one working application for operational product teams.

The app is designed for day-to-day catalog and image operations: scan folders, inspect images, validate data, rename/copy files, create reports, and work with synced OneDrive/SharePoint libraries without forcing unnecessary full-file downloads.

## Highlights

- Unified desktop app for product data and product image workflows.
- Dedicated modules for Data QC, Image Edit, Images Check, Packshot Browser, EAN Sorter, and EAN Renamer.
- Local backend bridge for filesystem-safe operations, image metadata, reports, and copy/rename jobs.
- Packshot Browser can scan synced folders without requiring an Excel input file.
- Cloud-aware preview flow for OneDrive/SharePoint files:
  - uses Windows cached thumbnails first,
  - falls back to SharePoint online thumbnails when authenticated,
  - avoids full image download until the user explicitly copies/downloads selected files.
- Output reports for traceability, including CSV/Excel-style workflow reports.

## Modules

| Module | Purpose | Key Capabilities |
| --- | --- | --- |
| **Data QC** | Audit product master data | Validate fields, apply rules, generate quality and missing-data reports |
| **Image Edit** | Batch product image preparation | Resize, canvas operations, background/removal-upscale flows, export outputs |
| **Images Check** | Review image folders | Recursive scanning, gallery/slideshow review, hover details, delete rejected files |
| **Packshot Browser** | Browse and collect packshot images | Scan folders, group by EAN/folder, search, hover preview, select and copy files |
| **EAN Sorter** | Sort files by EAN/barcode | Scan folders, detect EANs, organize outputs, create reports |
| **EAN Renamer** | Rename/copy product images by EAN | Drag-and-drop categorization, duplicate groups, prefixed naming, undo support |

## Packshot Browser

Packshot Browser is the newest workflow in GRIMOIRE. It was built to replace rigid Excel-driven search flows with direct folder browsing.

Core workflow:

1. Choose a source folder.
2. Scan all image files recursively.
3. Review folders and EAN groups; selecting a parent folder includes images from its child folders.
4. Search by EAN, filename, folder, or keyword.
5. Hover over images to see a larger preview and detailed metadata.
6. Select visible images or individual files.
7. Choose an output folder.
8. Copy selected files while preserving folders or grouping by EAN.
9. Generate a `packshot_browser_report.csv` for traceability.

Cloud-file behavior:

- Local files use normal thumbnails and metadata.
- Cloud-only OneDrive/SharePoint files do not trigger full image reads for preview.
- The app first asks Windows for cached Explorer thumbnails and converts those cached bitmaps without reading the original file.
- If Windows has no cached thumbnail, the app tries SharePoint online thumbnails using the existing authenticated token cache.
- Full file access is only triggered by an explicit copy/download action.

## Requirements

- Windows 10/11
- WebView2 Runtime
- Python with the backend dependencies installed
- Node.js/npm for frontend development builds
- .NET SDK for desktop builds
- Optional: OneDrive/SharePoint sync client for cloud-aware packshot browsing

## Credits

Credits belong to **MDX Team**.

| Role | Name |
| --- | --- |
| Building & Planning | Damien |
| Idea & Planning | Tomasz |
| Tester | Tyson |

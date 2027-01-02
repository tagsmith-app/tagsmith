# TagSmith

**A desktop app for viewing and batch-editing media file metadata**

Fix wrong dates, add GPS, and edit titles, captions, keywords and copyright on hundreds of photos and videos at once – offline by default, no accounts required.

## Download

**[Get TagSmith from the Microsoft Store →](https://apps.microsoft.com/detail/9PL73JZKCG80?hl=en-us&gl=US&ocid=pdpshare)**

*(Free, Windows 10/11. AI credits are an optional purchase.)*

Website: [tagsmith.app](https://tagsmith.app/) · [FAQ](https://tagsmith.app/faq/) · [Privacy policy](https://tagsmith.app/privacy/)

## Features

- **View all dates at a glance** – See filesystem, EXIF, XMP, and QuickTime dates side-by-side with an integrated preview pane
- **Edit timestamps** – Batch-edit EXIF, XMP, QuickTime, and filesystem timestamps; double-click any date cell to edit inline
- **Time Shift** – Fix an incorrect camera clock by shifting all selected timestamps by hours, minutes, or seconds
- **GPS tagging** – Add, edit, or erase GPS coordinates with an offline city database (68,000 cities, no internet required)
- **GPS Erase** – Remove GPS coordinates before sharing. Place names are separate fields with their own erase button, and a GPS track recorded inside a video can't be removed. The old coordinates stay in the Undo record on your computer until your next Apply
- **GPS Propagation** – Geotag DSLR files from your phone's GPS trail using timestamp proximity
- **Offline reverse geocoding** – Convert GPS coordinates to city and country text entirely offline
- **Titles, captions and copyright** – Add a title, caption, creator, copyright and stars to one photo or hundreds at once. Save your own name and copyright, and fill them in with one click
- **Keywords** – See all keywords in your photos in one list, and add, remove or replace them across a whole selection. Keyword trees from Lightroom and digiKam are updated too
- **Sync** – A photo can store the same title or keywords in several places, and they can disagree. See the copies side by side, and make them match
- **Place names** – Add country, state, city and sublocation, saved in both XMP and IPTC in JPG photos
- **Filename date recovery** – Extract capture dates from structured filenames using flexible token patterns (useful for WhatsApp photos, screenshots, and scans)
- **Sampler tools** – Copy date, time, or GPS from one file and apply it across hundreds with live before/after previews
- **Edit queue** – Stage multiple selections and changes, review together, then apply in one batch with per-file status tracking
- **Preview before applying** – Review exactly what will change before writing to any file
- **Search every field** – Search all the metadata of a photo, from the lens to the serial number
- **Undo Last Apply** – Put the files from your last Apply back the way they were, even after restarting TagSmith. Files you changed, renamed or deleted since are left alone and listed
- **Keyboard-driven workflow** – Norton Commander-style navigation for power users
- **AI landmark identification** *(optional)* – Identify landmarks and batch-geotag using Google Gemini and Google Places, with [TagSmith Credits](https://tagsmith.app/pricing/) (prepaid, with 5 free credits to try it) or your own Google API key. Off by default; it sends a reduced-size preview of the photos you choose, never the original files

## Supported Formats

| Category | Formats |
|----------|---------|
| **Images** | JPG, PNG, HEIC, TIFF, GIF, BMP, WebP |
| **RAW** | CR2, NEF, ARW, DNG, ORF, RW2, RAF, ERF, MRW, RAW |
| **Video** | MP4, MOV, M4V, M4A, MKV, WMV, 3GP |

## How It Works

1. **Open a folder** – Select a folder to scan for media files
2. **Select files** – Use checkboxes, click, or keyboard shortcuts to select files
3. **Make changes** – Edit dates inline, look up GPS, add titles and keywords, shift timestamps, or parse dates from filenames
4. **Preview & Apply** – Review all pending changes, then apply in one batch. If you change your mind, undo your last Apply

## Support & Feedback

- **Bug reports**: [Open an issue](https://github.com/tagsmith-app/tagsmith/issues)
- **Feature requests**: [Open an issue](https://github.com/tagsmith-app/tagsmith/issues)

## About This Repository

This repository is for **issue tracking and documentation only**. TagSmith is proprietary software; source code is not published here.

Official releases are distributed exclusively through the [Microsoft Store](https://apps.microsoft.com/detail/9PL73JZKCG80?hl=en-us&gl=US&ocid=pdpshare).

**Why no standalone installer?** A signed installer outside the Store requires a code signing certificate (~$300–500/year) – not practical for a free solo project. The Store version is free, signed by Microsoft, and auto-updates. If demand for a direct download grows, a GitHub Release becomes more feasible and I'll revisit it.

---

*TagSmith uses [ExifTool](https://exiftool.org/) by Phil Harvey for metadata processing and [GeoNames](https://www.geonames.org/) data (CC BY 4.0) for offline reverse geocoding.*

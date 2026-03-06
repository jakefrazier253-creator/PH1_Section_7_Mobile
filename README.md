# Site Recon — Field Companion

A mobile-friendly web app for collecting Phase I Environmental Site Assessment (ESA) field reconnaissance data on your phone during site visits. Built for environmental consultants following the ASTM E1527-21 standard.

**No install required** — open it in your phone browser and start collecting data.

## Features

- **14-item ASTM E1527-21 checklist** — tap to mark observed conditions, add compass directions and notes for each
- **Photo capture** — take photos with your camera or select from your camera roll, add captions, assign categories, and link photos to specific checklist findings
- **Adjacent property observations** — document environmental concerns and land use for all 8 compass directions
- **Offline-first** — all data saves to your browser's local storage. No account, no server, no internet required after the page loads
- **Export** — download structured JSON or plain text summaries to transfer field data to your report

## How to Use

1. Open the app on your phone (bookmark it for easy access)
2. Fill in site visit details on the **Info** tab
3. Walk the site and record observations on the **Check** tab — tap the checkbox for any condition you observe, then expand to add location, notes, and photos
4. Document adjacent properties on the **Adjacent** tab
5. Review and manage all photos on the **Photos** tab
6. When finished, go to the **Export** tab and download your data

## Photo Transfer Workflow

The exported JSON file contains photo metadata (captions, categories, linked findings) but not the actual image files — this keeps the export small and fast. Transfer your photos to your computer separately via AirDrop, USB cable, or cloud storage. The companion desktop app matches photos automatically using file size.

## Privacy

This app runs entirely in your browser. No data is ever sent to a server. Your field notes, photos, and all other data stay on your device in local storage. Clearing your browser data will erase saved information — always export before clearing.

## Development

This is a single self-contained HTML file with no build step, no dependencies, and no framework. To run it locally, just open `index.html` in a browser. To deploy, host the file on any static web server (GitHub Pages, Netlify, etc.).

## License

MIT License — see [LICENSE](LICENSE) for details.

---

Built by [Adapt Consulting](https://www.adaptnw.com) for environmental site assessment fieldwork.

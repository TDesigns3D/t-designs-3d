# T Designs 3D website

A static GitHub Pages website for T Designs 3D.

## Included
- `index.html` — branded homepage and model catalogue.
- `clicker-designer.html` — interactive browser-based clicker concept designer with shape, dimensions, text, icon, colour, image selection, 3D preview, settings save/load and STL concept export.
- `assets/` — company logo.
- `GITHUB-SETUP-GUIDE.md` — publishing instructions.

## Important prototype limitations
The clicker designer is an early-stage concept tool. The exported STL is a simplified preview mesh, not a validated functional clicker design. It does not yet implement a correctly engineered Cherry MX socket, reliable tolerances, full text/image embossing, multi-part colour-separated export, or native 3MF. Imported SVG and 3D files are not converted in this build. Test and inspect any exported mesh in a slicer before printing or selling it.

The 3D preview uses Three.js from a public CDN, so the designer requires an internet connection when opened.

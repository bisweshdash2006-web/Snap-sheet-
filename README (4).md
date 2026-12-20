# 📸 SnapSheet – Smart Passport Photo Maker

> Upload one photo, get a print-ready A4 sheet of passport photos. Free, private, works offline.

**Created by Biswesh Dash**

SnapSheet turns a single photograph into a professional A4 PDF filled with identical passport photos at the exact physical size. No Photoshop, no login, no server. Everything runs inside your browser, so your photo never leaves your device.

---

## ✨ Features

**Photo**
- Upload from gallery, files or camera (JPG, JPEG, PNG, WEBP) or drag and drop
- Drag to reposition, zoom, rotate by 90° or fine angle
- Auto-position face (uses the browser's face detector where supported, otherwise a centred head-and-shoulders framing)

**Sizes**
- Indian passport: 35 × 45 mm
- Standard 2 × 2 inch: 51 × 51 mm
- Custom size in millimetres

**A4 layout**
- Exact A4 (210 × 297 mm), portrait or landscape
- Maximum number of photos is calculated automatically
- Choose photos per sheet, or enter **total photos needed**: extra sheets are added automatically
- Adjustable margin and spacing, "spread evenly" option, optional cut lines
- White background, photos are never stretched
- Live preview with zoom in, zoom out and fit

**Export**
- PDF in four qualities: 1080p (~164 DPI), 2K (~219 DPI), **4K (~328 DPI, default)**, 8K (~657 DPI)
- Download PDF, whole sheet as PNG or JPG, or a single photo
- Share to **WhatsApp** (optional phone number) or any app through the share sheet
- Print directly from the app

**App**
- Installable PWA for Windows and Android
- Works fully offline after the first visit
- Recent projects saved locally, with share and remove options
- No account, no tracking, no uploads

---

## 🚀 Quick start

### Run locally
```bash
# from this folder
python -m http.server 8080
```
Open `http://localhost:8080`. A service worker needs `http://localhost` or `https`, so do not open `index.html` by double-clicking if you want offline mode.

### Host free on GitHub Pages
1. Create a new repository and upload **all files and folders** from this project (keep `lib/` and `icons/`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.

### Install as an app
- **Android (Chrome):** open the link, then menu → *Install app* (or use the in-app **Install app** button).
- **Windows (Edge or Chrome):** open the link, then click the install icon in the address bar.
- **iPhone (Safari):** Share → *Add to Home Screen*.

Open it once while online. After that it works without internet.

---

## 🖨️ Printing tips (important for exact size)
1. Print the **PDF**, not a screenshot.
2. Paper size: **A4**.
3. Scale: **100% / Actual size**. Turn off "Fit to page" and "Shrink to fit".
4. Margins: set to default or none; the layout already has its own margins.
5. Measure one photo with a ruler to confirm 35 × 45 mm (or your chosen size).

---

## 📐 How the layout works
- Usable area = page size − 2 × margin
- Columns = ⌊(usable width + spacing) / (photo width + spacing)⌋, rows are calculated the same way
- The grid is centred on the page, or spread evenly if that option is on
- Photos are rendered at the selected quality from the original image, then placed at exact millimetre positions in the PDF

---

## 🗂️ Project structure
```
.
├── index.html          # the whole app (UI, layout engine, PDF export)
├── manifest.json       # PWA manifest
├── sw.js               # service worker (offline cache)
├── lib/
│   └── jspdf.umd.min.js  # PDF library (stored locally for offline use)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md
```

## 🛠️ Tech
HTML5, CSS3, vanilla JavaScript, Canvas API, [jsPDF](https://github.com/parallax/jsPDF), Service Worker, Web App Manifest, localStorage.

---

## 🔒 Privacy
- All processing happens locally in your browser.
- Photos are never uploaded to any server and are not saved. Only your layout settings (size, margins and so on) are stored in local storage as "recent projects".
- Use **Reset & start new sheet** or **Clear all recent** to remove saved items.

---

## ✅ Testing checklist
- [ ] Windows 10 and 11 (Edge, Chrome)
- [ ] Android phones (Chrome)
- [ ] JPG, PNG and WEBP uploads
- [ ] Printed photo measured with a ruler
- [ ] PDF opens in Chrome, Adobe Reader and a phone PDF viewer
- [ ] Offline mode after first visit

## ⚠️ Known limitations
- Auto face detection depends on browser support; otherwise adjust manually.
- 8K quality creates large files and can be slow on low-end phones. Use 4K for normal printing.
- "Sheet as PNG/JPG" exports only the first sheet and is capped at 4K. Use the PDF for multi-sheet jobs.
- WhatsApp file sharing from a PC downloads the PDF, and you attach it in the chat.
- This is a PWA. A native `.exe` or `.apk` needs Tauri or Capacitor packaging.

## 🔄 Updating the app
Edit the files, then change the version in `sw.js` (for example `snapsheet-v3`) so installed copies refresh.

---

## 👤 Author
**Biswesh Dash**

Made with ❤️ for anyone who needs a quick, accurate passport photo sheet.

# 🔍 FORENSIX – Digital Forensics Platform

> A browser-based digital forensics and evidence investigation platform. Register evidence, analyze files, generate SHA-256 hashes, verify integrity, extract metadata and produce investigation reports. Everything runs locally in your browser, so no file is ever uploaded to a server.

## 👤 Author

| | |
|---|---|
| **Name** | Muhammad Muneeb |
| **Project** | Digital Forensics – Semester Project |
| **GitHub** | [@MuhammadMuneeb898](https://github.com/MuhammadMuneeb898) |
| **LinkedIn** | [Muhammad Muneeb](https://www.linkedin.com/in/muhammad-muneeb-994612448) |
| **University** | KFUEIT (Khawaja Fareed University of Engineering & Information Technology) |
| **Roll No.** | INFT242101062 |
| **Semester** | 6th |

## 📖 About the Project

FORENSIX is a front-end web application that imitates the workflow of a small forensic lab. An investigator registers a file as evidence, the system fingerprints it with SHA-256, examines its real file type from its byte signature, extracts embedded metadata, and later re-checks the file to prove it has not been modified. Finally, a printable investigation report can be generated.

It is built with plain **HTML, CSS and JavaScript**, with no frameworks, no backend and no external libraries.

## ✨ Features

| Module | What it does |
|---|---|
| **Dashboard** | Overview with counters (evidence registered, files analyzed, integrity checks, reports), quick actions, forensic workflow, recent evidence and recent activity log. |
| **Evidence Files** | Register files as evidence. Each gets a unique Evidence ID, size, type, timestamp and SHA-256 fingerprint. View details, copy the hash or delete records. |
| **File Analysis** | Detects the **true file type from magic bytes** (not just the extension) and flags mismatches. Supports PNG, JPEG, GIF, PDF, ZIP, RAR, 7-Zip, Windows EXE, ELF, SQLite, MP3, WAV, MP4, CAB and text files. |
| **Integrity Check** | Re-hashes a file and compares it with the registered SHA-256 to show whether it is **intact or modified**. |
| **Hash Generator** | Generates the SHA-256 hash of any file, with a copy-to-clipboard button. |
| **Metadata Viewer** | Reads embedded metadata directly from file bytes: **EXIF, GPS, XMP, IPTC, ICC profile, PNG chunks**, and GIF / WebP / BMP / TIFF headers, plus forensic observations. |
| **Investigation Reports** | Generates a downloadable **HTML report** (open it in a browser and print to PDF) with case title, description, evidence table and hashes. |
| **Local Storage** | Evidence records, activity and counters are saved in the browser (`localStorage`), so they remain after a refresh. |
| **Responsive UI** | Off-canvas sidebar menu that works on desktop and mobile. |

## 🛠️ Technologies Used

- **HTML5**: structure
- **CSS3**: styling and responsive layout
- **JavaScript (ES6+)**: application logic
- **Web Crypto API** (`crypto.subtle`): SHA-256 hashing
- **File / ArrayBuffer APIs**: reading raw file bytes
- **localStorage**: saving data in the browser

## 📂 Project Structure

```
FORENSIX/
├── index.html        # Main page and all interface sections
├── css/
│   └── style.css     # Styling and responsive design
├── js/
│   ├── app.js        # Main logic: navigation, evidence, hashing, integrity, reports
│   └── metadata.js   # Metadata extraction module (EXIF, GPS, XMP, IPTC, etc.)
├── assets/           # Reserved for images/screenshots
├── LICENSE
└── README.md
```

## ⚙️ Installation & Setup Guide

### Requirements
- A modern web browser (Google Chrome, Microsoft Edge, Firefox)
- *(Optional)* [Visual Studio Code](https://code.visualstudio.com/) with the **Live Server** extension
- No database, no Node.js, no internet connection needed

### Step 1: Get the project

**Option A: Clone with Git**
```bash
git clone https://github.com/MuhammadMuneeb898/DIGITALFORENSICS.git
cd DIGITALFORENSICS
```

**Option B: Download ZIP**
1. Open the repository on GitHub.
2. Click **Code → Download ZIP**.
3. Extract the ZIP file.

### Step 2: Run the project

> ⚠️ **Important:** SHA-256 hashing uses the browser's Web Crypto API, which only works in a *secure context* (`localhost` or `https`). Opening `index.html` by double-click (`file://`) may show an error. Use one of the methods below.

**Method 1: VS Code Live Server (recommended)**
1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server**.
4. The app opens at `http://127.0.0.1:5500` (or `http://localhost:5500`).

**Method 2: Python**
```bash
python -m http.server 5500
```
Then open **http://localhost:5500** in your browser.

**Method 3: Node.js**
```bash
npx serve .
```

## 🚀 How to Use

1. **Open the Dashboard** to see the overview. Use the ☰ menu to navigate.
2. **Evidence Files:** click to choose a file and register it. Its Evidence ID and SHA-256 hash are generated and saved.
3. **File Analysis:** select any file to see its real type, size and signature details.
4. **Hash Generator:** select a file to get its SHA-256 hash and copy it.
5. **Integrity Check:** select the same file again later to check whether it has changed since registration.
6. **Metadata Viewer:** select an image to extract EXIF/GPS/XMP and other embedded metadata.
7. **Investigation Reports:** enter a case title and description, then click generate to download the report.

## 🔒 Privacy

All processing happens **locally in your browser**. Files are never uploaded or sent anywhere.

## ⚠️ Disclaimer

This is an **academic project** for learning purposes. Its reports do not constitute a certified chain of custody and are not legal evidence.

## 📸 Screenshots

*(Add screenshots to the `assets/` folder and link them here, for example:)*

```markdown
![Dashboard](assets/dashboard.png)
```

## ✍️ Signature

**Developed by Muhammad Muneeb**
© 2026 Muhammad Muneeb. Released under the [MIT License](LICENSE).

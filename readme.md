# Image Pro Batch Enhancer

A fast, privacy-first, browser-based image enhancement and document digitization engine. Designed for bulk scanning workflows, it supports multi-folder batch processing, perspective deskewing, white balance calibration, and individual RGB channel control—all running **100% locally** in your browser with zero server uploads.

🌐 **Live App:** [imageenhancer.ibnularabifoundation.org](https://imageenhancer.ibnularabifoundation.org)

---

## ✨ Key Features

### 📂 Multi-Folder & Drag-and-Drop Workflow
* **Full-Window Drag & Drop:** Drop single images, multiple files, or multiple nested folders directly anywhere on the window.
* **Subfolder Queue Management:** Appends newly dropped folders to the active queue, naturally sorts pages (`1, 2, 10`), and tracks every subfolder in the **Folder Bar** above the thumbnail strip.
* **Exact Hierarchy Export:** Automatically packages processed images into a single `.zip` archive while preserving the exact original folder and subfolder structure.

### 🎯 Flexible Apply Targets
* **Active:** Apply edits only to the currently viewed page.
* **Current Folder:** Synchronize adjustments across every page inside the active subfolder.
* **All Images:** Clone settings across the entire loaded batch queue.

### 🎨 Color & White Balance Calibration
* **Auto Correct:** Automatically neutralizes blue or yellow color casts.
* **Pick White (Eyedropper):** Samples a 5×5 pixel average around your click to set a bright white point for scanned pages.
* **Individual Color Channels:** Dedicated **Red, Green, and Blue** sliders to surgically dial back stubborn color casts without altering overall exposure.

### 📐 Geometry & Image Adjustments
* **4-Point Perspective Crop:** Drag corner handles to warp skewed documents flat.
* **Auto Deskew:** Automatically detects and straightens crooked scans (up to ±12°).
* **One-Click Enhancements:** **Auto Levels** and **Auto Sharpen** (25% sharpening matrix) for faded ink and low-contrast scans.
* **Manual Controls:** Fine-tune Sharpen, Skew Angle, Brightness, Contrast, Saturation, Exposure, Temperature, and Tint.

### 💾 Memory Presets & Export
* **Memory Presets:** Save your current slider and white balance configuration to browser `localStorage` and reapply it to future batches in one click.
* **Format & Resize Controls:** Export as **WEBP**, **JPEG**, or **PNG** with adjustable quality, custom width/height resizing (with Auto aspect ratio), or keep original dimensions.

---

## 🛠️ Tech Stack

* **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
* **Image Processing:** Native HTML5 Canvas 2D API
* **Archiving:** [JSZip](https://stuk.github.io/jszip/) (via CDN)
* **Hosting:** Cloudflare Pages (linked to GitHub)

---

## 📁 Project Structure

```text
image-pro-enhancer/
├── index.html      # Application layout, styling, and UI controls
├── app.js          # Canvas processing engine, multi-folder queue, and ZIP export logic
└── README.md       # Project documentation
```

---

## 🚀 Running Locally

Because the application runs entirely client-side with no build step required:

1. Clone the repository:
   ```bash
   git clone https://github.com/abrarshahi-1/image-pro-enhancer.git
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).

---

## ☁️ Deployment (Cloudflare Pages)

This project is configured for zero-config deployment on **Cloudflare Pages**:

1. Connect the `abrarshahi-1/image-pro-enhancer` GitHub repository in **Cloudflare Dashboard → Workers & Pages → Pages**.
2. Leave **Framework preset**, **Build command**, and **Build output directory** empty.
3. Every commit pushed to the `main` branch automatically deploys to production.

---

## 🔒 Privacy

All image processing, cropping, color math, and ZIP compression happen exclusively in your device's browser memory. No files are ever uploaded to an external server.
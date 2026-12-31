# Image Studio

**Image Studio** is a lightweight, browser-based batch image editor and quick resizer. Built as a self-contained web application, it lets users upload, edit, transform, watermark, and export multiple images directly in their browser without needing external software or server uploads.

---

## 🌐 Live Demo

Try the live application hosted via GitHub Pages:

**[Launch Image Studio Live Demo](https://uzairsuriya.github.io/image-studio/)**

*(Note: Once you enable GitHub Pages in your repository settings using the steps below, your app will be live at this URL.)*

---

## ✨ Features

### 📂 Batch Workflow & Convenience
* **Multi-Image Support:** Drag-and-drop multiple files, select from file explorer, or paste directly from the clipboard using `Ctrl + V`.
* **Broad Format Compatibility:** Supports importing **JPG, PNG, WebP, GIF, BMP, SVG, and AVIF** files.
* **Batch Editing:** Apply edits simultaneously across all selected images (`Select all` / `Clear`).
* **History & Comparison:** Built-in **Undo / Redo** controls, a **Hold to see original** preview toggle, and a **Theme** switcher.

### 🛠️ Full Editor Tools
* **Resize:**
  * Resize using presets, exact pixel dimensions (width/height), percentage scaling, or longest-side constraints.
  * Smart aspect-ratio handling: *Fill and trim edges*, *Fit whole image with custom/transparent padding*, or *Stretch*.
* **Crop & Rotate:**
  * Freehand crop drawing or centered shape cropping.
  * 90-degree left/right rotation and horizontal/vertical flipping.
* **Adjustments & Filters:**
  * One-click **Auto enhance**, manual adjustments, and preset visual filters.
* **Text & Watermarking:**
  * Overlay custom text with selectable typography (**Sans, Serif, Mono, Script**) and positioning.
  * Add and position custom image logos/watermarks.
* **Frame & Background:**
  * Add custom-colored borders and remove solid, single-color backgrounds touching the edges (exportable as transparent PNG or WebP).

### ⚡ Quick Resize Mode
* A streamlined 3-step workflow (**Add pictures → Choose size → Download**) designed for rapid resizing, aspect-ratio fitting, and file-size compression.

### 💾 Advanced Export Options
* **Multiple Output Formats:** Export in standard web formats as well as lossless **PNG, BMP, and TIFF**.
* **Compression Control:** Adjust quality sliders (1–100) and set a target maximum file size in **KB**.
* **Dynamic File Naming:** Batch-rename outputs using variables like `{name}`, `{n}` (index), `{w}` (width), and `{h}` (height).

---

## 🛠️ Technologies Used

* **HTML5:** Semantic structure and HTML5 Canvas API for client-side image manipulation and rendering.
* **CSS3:** Responsive layout, custom styling, and theme switching.
* **Vanilla JavaScript:** Client-side file handling, clipboard paste events, batch state management, and image processing.

---

## 🚀 Setup & Local Usage

Because **Image Studio** runs completely client-side, no build tools, Node.js, or backend servers are required.

### 1. Clone the Repository
```bash
git clone https://github.com/UzairSuriya/image-studio.git
```

### 2. Navigate to the Project Folder
```bash
cd image-studio
```

### 3. Open in Your Browser
* Double-click `index.html` to open it directly in Chrome, Firefox, Edge, or Safari.
* *(Optional)* Serve it locally using the **VS Code Live Server / Live Preview** extension or Python:
  ```bash
  python -m http.server 8000
  ```
  Then visit `http://localhost:8000` in your browser.

---

## 🌍 How to Host for Free on GitHub Pages

You can deploy this project online for free in under a minute using GitHub Pages:

1. Open your repository on GitHub: `https://github.com/UzairSuriya/image-studio`
2. Click on the **Settings** tab at the top of the repository page.
3. In the left sidebar, under the **Code and automation** section, click **Pages**.
4. Under **Build and deployment** → **Source**, ensure **Deploy from a branch** is selected.
5. Under **Branch**, select **`main`** (and keep the folder set to **`/ (root)`**), then click **Save**.
6. Wait 1–2 minutes and refresh the page. Your live site link (`https://uzairsuriya.github.io/image-studio/`) will appear at the top of the Pages settings screen.

*(Tip: You can also paste that live URL into the **Website** field under your repository's **About** section on the main code page so visitors can find it easily.)*

---

## 📸 Screenshots

*(Tip: Add a screenshot of the Editor and Quick Resize views here once deployed!)*

```markdown
![Image Studio Preview](screenshot.png)
```

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

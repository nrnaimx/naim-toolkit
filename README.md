# Naim Toolkit

> ## 🚀 Coming Soon
>
> **Naim Toolkit is currently in development and coming soon.**

**Naim Toolkit** is a Windows optimization suite built in **Rust** with **eframe / egui** and native **Win32** integration — one fast, focused app for cleaning, analyzing, securing, and tuning your PC, plus built-in PDF and image studios.

🌐 **Project page:** [https://www.nrnaim.com/projects/naim-toolkit-windows](https://www.nrnaim.com/projects/naim-toolkit-windows)

---

## ✨ Full Feature List

### 🖥️ System Cleanup

- **Dashboard** — a single at-a-glance view of system health, storage use, memory use, and cleanup opportunities, so you can see what needs attention before you change anything.
- **Turbo cleanup** — a one-pass, guided cleanup that runs the common cleanup targets together and reports what was reclaimed.
- **TEMP files** — find and clear temporary files left behind by Windows and applications in user and system temp folders.
- **Recycle Bin** — review Recycle Bin contents by drive and empty it as part of a cleanup pass.
- **Cache cleanup** — clear application and system caches that grow over time, with per-category sizes shown before removal.
- **Crash dumps** — locate memory dumps and crash reports, see how much space they hold, and remove the ones you no longer need.
- **Space Lens** — visualize what is taking up space on your drives, drilling from a whole drive down into the folders and files that use the most room.
- **Duplicate finder** — find duplicate files with fast **XXH3** hashing for candidate matching and **SHA** verification before anything is removed, so identical names alone never decide a match.
- **Dev caches** — clean up developer caches that quietly grow over time, including package, build, and tooling caches.
- **Empty folders** — scan for empty folders left behind by installers and removed projects, review the list, and remove them in bulk.

### 🔐 Security

- **File shredder** — permanently overwrite and remove sensitive files so they are not recoverable through ordinary means.
- **Hash verifier** — verify file integrity with **SHA** checksums and compare a file against a known-good hash before you trust it.
- **Startup manager** — review what launches with Windows, and enable or disable startup entries to shorten boot time and cut background load.
- **Uninstaller** — remove installed programs from one list, with publisher, size, and install information shown for each entry.

### ⚙️ Performance & Tweaks

- **RAM tools** — monitor memory pressure and reclaim standby and unused memory when the system needs headroom.
- **Network tweaks** — review and apply Windows network settings from one place, with each tweak explained before it is applied.
- **Hardware monitor** — live CPU, memory, disk, and system information for a quick read on machine health.
- **Scheduler** — schedule cleanup and maintenance tasks to run automatically on a cadence you choose.
- **System tray** — keep Naim Toolkit one click away from the Windows tray, with quick actions without opening the full app.
- **HUD overlay** — a lightweight heads-up display for key system stats while you work or play.
- **NTFS tools** — inspect NTFS volumes and file-system details, including volume information and storage health signals.

### 📄 PDF Studio — 21 Tools

A complete PDF workspace built into the toolkit:

1. **Merge** — combine multiple PDFs into one document.
2. **Split** — break a PDF into separate files by page or range.
3. **Extract pages** — pull selected pages into a new PDF.
4. **Delete pages** — remove unwanted pages from a document.
5. **Reorder pages** — rearrange pages into the right sequence.
6. **Rotate pages** — fix page orientation, one page or many.
7. **Compress** — reduce PDF file size for sharing and storage.
8. **PDF to images** — export pages as image files.
9. **Images to PDF** — build a PDF from a set of images.
10. **Extract text** — pull the text layer out of a PDF.
11. **Extract images** — save embedded images from a PDF.
12. **Add watermark** — stamp text or an image across pages.
13. **Page numbers** — add page numbering in your chosen position and style.
14. **Header & footer** — add repeating header and footer content.
15. **Metadata editor** — view and edit title, author, and other document metadata.
16. **Password protect** — encrypt a PDF with a password you set.
17. **Unlock** — remove password protection from a PDF you can open.
18. **Redact** — permanently black out sensitive content.
19. **Annotate** — add notes and highlights to pages.
20. **Repair** — attempt recovery of damaged or unreadable PDFs.
21. **Inspect** — view document structure, page count, and file information at a glance.

### 🖼️ Image Studio

- **Format conversion** — convert between common image formats, including PNG, JPEG, WebP, BMP, GIF, and TIFF.
- **Adjustments** — brightness, contrast, saturation, hue, exposure, and gamma, plus grayscale and invert effects.
- **Resize, crop & transform** — resize by pixels or percentage, crop, rotate, and flip images.
- **EXIF tools** — view EXIF metadata such as camera, date, and settings, and strip metadata before sharing.
- **Color palette** — extract the dominant colors from an image as a ready-to-use palette.
- **Base64** — encode an image to Base64 text and decode Base64 back into an image.
- **Similar-image finder** — use **dHash** perceptual hashing to spot near-duplicate images, not just exact copies.
- **Batch processing** — apply conversion, resizing, and adjustments to many images at once, parallelized with **Rayon** for speed.

---

## 🛠️ Built With

| Layer | Technology |
| --- | --- |
| Language | **Rust** |
| Interface | **eframe / egui** |
| Windows integration | Native **Win32** APIs |
| Parallel processing | **Rayon** |
| Fast hashing | **XXH3** |
| Integrity verification | **SHA** checksums |
| Image similarity | **dHash** perceptual hashing |

---

## 🚀 Coming Soon

Naim Toolkit is in active development. Follow the project page for updates:

🌐 [https://www.nrnaim.com/projects/naim-toolkit-windows](https://www.nrnaim.com/projects/naim-toolkit-windows)

---

Made by [Naim Rahman](https://www.nrnaim.com)

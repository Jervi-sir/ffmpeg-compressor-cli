# ▓ vcrush

> **vcrush** is a high-performance, CLI-first video and image compression tool powered by `ffmpeg`. It is designed to make multi-file compression fast, simple, and visual, while ensuring your files hit exact target sizes for sharing on messaging platforms.

---

## ✨ Features

- **🎬 Video Compression**: Intelligent **2-pass encoding** to hit specific targets (10MB, 25MB, 50MB, or Custom).
- **🖼 Image Compression**: Rapid conversion and resizing with support for **JPEG, WebP, and PNG**.
- **⌨ Interactive UI**: Select files with arrow keys and spacebar. Use pagination for large directories.
- **🛠 Advanced Controls**:
  - Customize audio bitrates or strip audio entirely.
  - Choose between **H.264 (universal)** and **H.265 (HEVC)** codecs.
  - Batch processing with real-time threaded progress bars.
  - Custom output suffixes and destination folders.
- **📊 Real-time Stats**: Live progress tracking and a detailed summary of reduction percentages when finished.

---

## 🚀 Quick Start

### 1. Requirements
Ensure you have `ffmpeg` installed on your system:

```bash
# macOS
brew install ffmpeg

# Linux
sudo apt install ffmpeg
```

### 2. Installation
Clone this repo or download the `vcrush` script, then move it to your path:

```bash
# Make it executable
chmod +x vcrush

# Move to your path (optional)
cp vcrush /usr/local/bin/vcrush
```

### 3. Usage
Run `vcrush` in any directory containing media files, or specify a path:

```bash
# Run in current folder
vcrush

# Point to a specific folder
vcrush ~/Desktop/my_videos
```

---

## 🕹 Controls

| Key | Action |
| --- | --- |
| `↑/↓` | Move cursor |
| `Space` | Toggle selection |
| `a` | Select all files |
| `c` | Clear selection |
| `←/→` | Change page (for large folders) |
| `Enter` | Confirm and continue |
| `q` | Quit |

---

## 🛠 How it Works

### Video: 2-Pass Encoding
To guarantee a specific file size (like 25MB for Discord), `vcrush` calculates the maximum allowable bitrate based on your target size and the duration of the video. It then performs a **two-pass encode**:
1. **Pass 1**: Analyzes the video stream to determine complexity.
2. **Pass 2**: Compresses the video using the calculated bitrate for optimal quality-to-size ratio.

### Image: Modern Formats
`vcrush` makes it easy to convert legacy formats (PNG/JPEG) into **WebP** for significant size reductions without visible loss in quality.

---

## 📝 License
MIT License. Created with ❤️ for fast media sharing.
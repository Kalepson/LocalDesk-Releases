# LocalDesk for Windows

Find documents by the words you remember. Search PDF and DOCX text, recognize scans in four languages offline and organize files in work folders.

[**Download LocalDesk.exe for Windows x64**](https://github.com/Kalepson/LocalDesk-Releases/releases/latest/download/LocalDesk.exe) · [Release notes and checksums](https://github.com/Kalepson/LocalDesk-Releases/releases/latest)

[**Download the LocalDesk 1.5.0 video tour**](https://github.com/Kalepson/LocalDesk-Releases/releases/download/v1.5.0/LocalDesk-1.5.0-Text-EN.mp4) · MP4 · 2:07 · English on-screen instructions, no narration

## Getting started

1. Quit any earlier LocalDesk version from the system tray.
2. Run LocalDesk.exe on Windows 11 x64. Your browser opens automatically. No separate Node.js installation is needed.
3. Connect a folder. Enable document text search only for folders you choose.
4. To stop the local server, quit LocalDesk from the system tray.

## Search scans with LocalDesk 1.12.2

In **My folders**, turn on **RapidOCR Hybrid + SQLite FTS5**. Choose which folders can be indexed for document text and which can be scanned for text in photos. Search for a phrase and select a result to jump to the matching PDF page.

- LocalDesk uses the bundled OCR models offline. OpenVINO accelerates supported CPUs, with ONNX Runtime as a fallback. No separate Python installation is needed.
- Keep the tab open while indexing. You can pause, resume and search files already processed. Use **High quality** in the preview for a second pass.
- The hybrid index stores text locally in plain text under `%LOCALAPPDATA%\LocalDesk\Index`. Disconnect a folder to remove its index entries. Switching off hybrid mode clears the current profile’s hybrid index.
- Check important numbers against the original. OCR can miss text or read similar characters incorrectly.

## Free use

You may download, install and run the official LocalDesk executable free of charge. No GitHub account is required. This permission does not grant rights to the LocalDesk source code. Third-party components retain their own licenses. See [third-party notices](https://github.com/Kalepson/LocalDesk-Releases/releases/latest/download/THIRD-PARTY-NOTICES.txt).

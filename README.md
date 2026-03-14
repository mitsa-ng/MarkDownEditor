# MarkDownEditor

A lightweight Markdown editor project.

## 📦 Repository Structure

- `MarkDownEditor.exe` — packaged application executable.
- `config/` — configuration resources (HTML, scripts, injection hooks).
  - `inject/custom.js` — custom injection script (e.g., click handling, analytics).
  - `www/` — web assets used by the editor.
  - `man/` — additional resources.

## 🚀 Running

### Windows

1. Run `MarkDownEditor.exe` by double-clicking it or via PowerShell:
   ```powershell
   .\MarkDownEditor.exe
   ```

### Development

This repository currently contains only the packaged executable and configuration assets. If you have source code elsewhere, use the appropriate build toolchain to regenerate `MarkDownEditor.exe`.

## 🧩 Configuration

- Edit `config/inject/custom.js` to adjust custom injection behavior (e.g., link handling, analytics).

## 📝 Adding Dependencies

If you add Python dependencies, list them in `requirements.txt`.

## 📌 Notes

- This project is currently a binary distribution; source files may be managed separately.

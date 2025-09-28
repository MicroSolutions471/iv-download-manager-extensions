# Upload Instructions for GitHub

## Step 1: Pack Your Extensions

1. **Pack Chrome Extension:**
   - Open Chrome → `chrome://extensions/`
   - Enable "Developer mode"
   - Click "Pack extension"
   - Root directory: `D:\Flutter Projects\iv_downloader\browser_extensions\chrome`
   - Click "Pack extension"
   - This creates `chrome.crx` - copy it to this folder

2. **Create Firefox XPI:**
   - Zip the `firefox` folder contents
   - Rename the zip to `iv-download-manager.xpi`
   - Copy it to this folder

## Step 2: Upload to GitHub

1. Go to: https://github.com/MicroSolutions471/iv-download-manager-extensions
2. Click "Add file" → "Upload files"
3. Drag and drop these files:
   - `chrome.crx`
   - `updates.xml` (already here)
   - `iv-download-manager.xpi`
   - `README.md` (already here)
4. Commit message: "Add extension files"
5. Click "Commit changes"

## Step 3: Enable GitHub Pages

1. Go to repository Settings
2. Scroll to "Pages" section
3. Source: "Deploy from a branch"
4. Branch: "main"
5. Folder: "/ (root)"
6. Click "Save"

## Step 4: Test Installation

Run this command as administrator:
```bash
install_extensions_with_hosting.bat
```

Your extensions will be available at:
- https://MicroSolutions471.github.io/iv-download-manager-extensions/updates.xml
- https://MicroSolutions471.github.io/iv-download-manager-extensions/chrome.crx
- https://MicroSolutions471.github.io/iv-download-manager-extensions/iv-download-manager.xpi

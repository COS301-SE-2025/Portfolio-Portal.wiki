# ⚙️ Setup & Installation  

## 8.1 Introduction  
Portfolio Portal has two main components:  
- **Backend Server (Node.js)** – Handles OCR, text extraction, and template logic.  
- **Frontend Application (React)** – Provides the user interface and renders the 3D portfolios.  

---

## 8.2 Prerequisites  

### Backend (OCR Server)  
- Node.js v18+ (with npm)  
- GraphicsMagick  
- Tesseract OCR  
- Poppler  
- Ghostscript  

**Ubuntu/Debian**  
```bash
sudo apt update
sudo apt install graphicsmagick tesseract-ocr poppler-utils ghostscript
```

**macOS (Homebrew)**
```bash
brew install graphicsmagick tesseract poppler ghostscript
```

**Windows**
```bash
Install: GraphicsMagick, Tesseract OCR for Windows, Poppler, Ghostscript.
```
Add them to your PATH environment variable.


### Frontend
- Node.js v18+
- npm or yarn

Navigate to the frontend folder and install dependencies.
```bash
cd frontend
npm install
```
# ⚙️ Setup & Installation

## Introduction

Portfolio Portal is a powerful tool for creating interactive 3D portfolios from uploaded documents. It consists of two primary components:

- **Backend Server (Node.js)**: Manages OCR processing, text extraction, template rendering, and API endpoints.
- **Frontend Application (React)**: Delivers a user-friendly interface for uploading files, previewing portfolios, and rendering 3D visualizations.

This guide walks you through the setup and installation process for both components. Ensure you meet all prerequisites before proceeding.

## Prerequisites

Before installing Portfolio Portal, verify that your system meets the following requirements:

- **Node.js**: Version 18 or higher (includes npm). Download from the official site: [[nodejs.org](https://nodejs.org/)](https://nodejs.org/)
- **Git**: For cloning the repository (if applicable)
- A code editor like VS Code for development

## Backend-Specific Dependencies

The backend relies on external tools for image processing, OCR, and PDF handling. Install these based on your operating system.

### Ubuntu/Debian

Run the following commands in your terminal:

```bash
sudo apt update
sudo apt install graphicsmagick tesseract-ocr poppler-utils ghostscript tesseract-ocr-eng
```

> **Note**: `tesseract-ocr-eng` installs English language data for OCR. If you need other languages, install additional packages like `tesseract-ocr-fra` for French.

### macOS (using Homebrew)

First, ensure Homebrew is installed (visit [[brew.sh](https://brew.sh/)](https://brew.sh/) if not). Then run:

```bash
brew install graphicsmagick tesseract poppler ghostscript
```

Homebrew will handle dependencies automatically. For additional OCR languages, use `brew install tesseract-lang`.

### Windows

Windows requires manual downloads and PATH configuration. Download the latest versions from official sources:

#### GraphicsMagick
- Download the Windows binary from [[graphicsmagick.org/download.html](http://www.graphicsmagick.org/download.html)](http://www.graphicsmagick.org/download.html)
- Choose the Q16 or Q8 version for your architecture (e.g., `GraphicsMagick-1.3.43-Q16-win64-dll.exe`)
- Install and add the installation directory (e.g., `C:\Program Files\GraphicsMagick-1.3.43-Q16`) to your PATH

#### Tesseract OCR
- Download from [[github.com/UB-Mannheim/tesseract/wiki](https://github.com/UB-Mannheim/tesseract/wiki)](https://github.com/UB-Mannheim/tesseract/wiki)
- Install the executable (e.g., `tesseract-ocr-w64-setup-5.4.0.20240606.exe`)
- Add the installation directory (e.g., `C:\Program Files\Tesseract-OCR`) to your PATH
- English language data is included by default; for others, download from [[github.com/tesseract-ocr/tessdata](https://github.com/tesseract-ocr/tessdata)](https://github.com/tesseract-ocr/tessdata)

#### Poppler
- Download the Windows binaries from [[poppler.freedesktop.org](https://poppler.freedesktop.org/)](https://poppler.freedesktop.org/)
- Extract the zip file (e.g., `poppler-24.09.0`) and add the `bin` folder (e.g., `C:\poppler-24.09.0\bin`) to your PATH

#### Ghostscript
- Download from [[ghostscript.com/releases](https://ghostscript.com/releases/)](https://ghostscript.com/releases/)
- Install the Windows version (e.g., `gs10101w64.exe`)
- Add the `bin` folder (e.g., `C:\Program Files\gs\gs10.10.1\bin`) to your PATH

#### To add to PATH:
1. Search for "Environment Variables" in Windows Search
2. Edit the "Path" variable under System Variables
3. Add the relevant directories and restart your terminal/Command Prompt

### Verification

After installation, verify the tools:

```bash
gm version                    # GraphicsMagick
tesseract --version          # Tesseract OCR
pdftotext -v                 # Poppler
gswin64c -v                  # Ghostscript on Windows
# or
gs -v                        # other OS
```

If any command fails, double-check your PATH.

## Frontend-Specific Dependencies

- Node.js v18+ (as above)
- npm (included with Node.js) or Yarn (install via `npm install -g yarn`)

## Installation Steps

Assuming you have the project files (e.g., cloned from a repository via `git clone <repo-url>`), follow these steps to install dependencies for both components.

### 1. Backend Installation

Navigate to the backend directory:
```bash
cd backend
```

Install Node.js dependencies:
```bash
npm install
```

If using Yarn:
```bash
yarn install
```

(Optional) Create a `.env` file in the backend root for configuration (e.g., API keys if required). Example:
```
PORT=5000
OCR_LANG=eng
```

### 2. Frontend Installation

Navigate to the frontend directory:
```bash
cd frontend
```

Install Node.js dependencies:
```bash
npm install
```

If using Yarn:
```bash
yarn install
```

## Running the Application

Once installed, you can start the backend and frontend separately.

### Starting the Backend

From the backend directory:
```bash
npm start
```

This runs the Node.js server (default port: 5000). Check `package.json` for custom scripts.

### Starting the Frontend

From the frontend directory:
```bash
npm start
```

This launches the React app (default: http://localhost:3000/). It should open in your browser automatically.

## Development Mode

- **Backend**: Use `npm run dev` if Nodemon is configured for auto-reloading
- **Frontend**: The default `npm start` supports hot-reloading

## Troubleshooting

- **Node.js Version Issues**: Use Node Version Manager (nvm) to switch versions:
  - Install from [[github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm)](https://github.com/nvm-sh/nvm)

- **OCR Errors**: Ensure Tesseract language data is installed and the `TESSDATA_PREFIX` environment variable points to the tessdata folder if needed

- **Permission Denied (Linux/macOS)**: Use `sudo` for installations or check file permissions

- **Windows PATH Issues**: Restart your system after updating PATH

- **Dependency Conflicts**: Run `npm audit fix` or delete `node_modules` and reinstall

If issues persist, check the project repository's issues page or console logs for errors.

For advanced configuration or contributions, refer to the project's README or documentation.
⚙️ Setup & Installation

Introduction
Portfolio Portal is a powerful tool for creating interactive 3D portfolios from uploaded documents. It consists of two primary components:

Backend Server (Node.js): Manages OCR processing, text extraction, template rendering, and API endpoints.
Frontend Application (React): Delivers a user-friendly interface for uploading files, previewing portfolios, and rendering 3D visualizations.

This guide walks you through the setup and installation process for both components. Ensure you meet all prerequisites before proceeding.

Prerequisites
Before installing Portfolio Portal, verify that your system meets the following requirements:

Node.js: Version 18 or higher (includes npm). Download from the official site: [nodejs.org](https://nodejs.org/).
Git: For cloning the repository (if applicable).
A code editor like VS Code for development.

Backend-Specific Dependencies
The backend relies on external tools for image processing, OCR, and PDF handling. Install these based on your operating system.
Ubuntu/Debian
Run the following commands in your terminal:
sudo apt update
sudo apt install graphicsmagick tesseract-ocr poppler-utils ghostscript tesseract-ocr-eng

Note: tesseract-ocr-eng installs English language data for OCR. If you need other languages, install additional packages like tesseract-ocr-fra for French.

macOS (using Homebrew)
First, ensure Homebrew is installed (visit [brew.sh](https://brew.sh/) if not). Then run:

brew install graphicsmagick tesseract poppler ghostscript



# Number Scanner (Frontend)

A simple frontend tool to extract numbers from text or images.

## Features
- Input text or upload image
- Extract numbers using regex (text) or OCR (images)
- Display extracted numbers

## Tech Stack
- HTML/CSS
- JavaScript (with Regex)
- Tesseract.js for OCR (optional)

## Usage
1. Open `index.html`
2. Input text or upload image
3. Click "Scan" to extract number

The Number Scanner frontend:
- *Allows input*: Users can paste text or upload an image.
- *Extracts numbers*: Uses regex for text input (e.g., "abc123" → ["123"]).
- *OCR capability*: Can use Tesseract.js to extract text (including numbers) from images.
- *Displays results*: Shows extracted numbers in a readable format.

It's a basic tool for simple number extraction tasks

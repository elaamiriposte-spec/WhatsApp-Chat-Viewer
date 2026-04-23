# WhatsApp Chat TXT → HTML Converter

## Overview

Build a simple, user-friendly tool that converts an exported WhatsApp chat `.txt` file into a styled HTML file that visually mimics the WhatsApp conversation layout.

---

## Requirements

### Input

* A `.txt` file exported from WhatsApp chat (standard format).
* The exported chat may include media references such as:

  * `IMG-20240101-WA0001.jpg`
  * `VID-20240101-WA0002.mp4`
  * `audio.opus`
* Messages follow typical WhatsApp export patterns:

  * `12/01/2024, 14:32 - John Doe: Hello`
  * `12/01/2024, 14:33 - You: Hi!`
* Multiline messages must be handled correctly.

---

### Output

* Generate a single `index.html` file.
* Include embedded or separate `styles.css`.
* The HTML file must work **locally** when opened in a browser.
* Media files should load correctly **if placed in the same folder** as the HTML file.

---

## Features

### 1. Parsing Logic

* Extract:

  * Timestamp
  * Sender name
  * Message content
* Handle:

  * Multiline messages
  * System messages (e.g., encryption notices)
  * Missing media files gracefully

---

### 2. UI / Styling (WhatsApp-like)

* Chat bubbles:

  * Right-aligned for "You"
  * Left-aligned for others
* Different colors for sent vs received messages
* Subtle timestamp display
* Show sender name for group chats
* Responsive layout (mobile-friendly)

---

### 3. Media Rendering

* Detect file references in messages
* Render appropriately:

  * Images → `<img>`
  * Videos → `<video controls>`
  * Audio → `<audio controls>`
* If a file is missing, show:

  ```
  Media not found: filename.jpg
  ```

---

### 4. Usability

* Clean, readable design similar to WhatsApp
* Scrollable chat container
* Optional: sticky header with chat name

---

### 5. Implementation Constraints

* Use plain HTML, CSS, and vanilla JavaScript (no frameworks)
* Everything must run client-side (no backend)
* Code should be well-structured and commented

---

### 6. Bonus Features (Optional)

* Drag-and-drop `.txt` file upload in browser
* Dark mode toggle
* Auto-detect "You" vs others

---

## Deliverables

* Full working code:

  * `index.html`
  * `styles.css` (or embedded styles)
  * `script.js` (if needed)

---

## Usage Instructions

1. Export a WhatsApp chat as `.txt` (include media if needed)
2. Place the generated `index.html` file in the same folder as the media files
3. Open `index.html` in a browser
4. View the conversation rendered in a WhatsApp-like interface

# WhatsApp Chat Viewer

A simple, local, and private tool to convert your exported WhatsApp `.txt` chat files into a beautiful, WhatsApp-styled HTML document.

## 🚀 How it Works
This tool runs **entirely in your browser**. No data is uploaded to any server. Your chat history remains completely private on your local machine.

## 📋 Instructions

### 1. Export your WhatsApp Chat
1. Open the specific WhatsApp conversation on your phone.
2. Tap the **three dots** (menu) in the top-right corner.
3. Tap **More** > **Export chat**.
4. Choose **Without Media** (unless you have manually moved your media files to your computer).
5. Save the resulting `.txt` file to your computer.

### 2. Prepare your Folder
1. Create a new folder on your computer (e.g., `MyChatExport`).
2. Move your `WhatsAppChatViewer.html` file into this folder.
3. **Optional:** If you have exported media (images, videos, or audio files), copy them into the same folder. The tool will automatically detect and display them if they are present.

### 3. Using the Viewer
1. Open the `WhatsAppChatViewer.html` file in your preferred web browser (Chrome, Firefox, Edge, or Safari).
2. Click the **"Choose File"** button and select your exported WhatsApp `.txt` file.
3. The tool will instantly parse the chat and display it in a familiar, bubble-style layout.

### 4. Saving your Chat
Once the chat has loaded in the viewer:
1. Click the green **"Download Rendered HTML"** button.
2. This will save a standalone `.html` file to your computer.
3. You can open this file anytime to view your chat without needing to re-upload the `.txt` file.

## ⚠️ Troubleshooting
*   **Media not showing?** Ensure the media files (like `IMG-2024.jpg`) are in the **exact same folder** as the HTML file.
*   **Browser compatibility:** If the file doesn't load, ensure you are using a modern, up-to-date web browser.
*   **Privacy:** If you are concerned about security, feel free to disconnect your internet after loading the page; the tool will continue to work perfectly, as it does not require an active network connection to process your file.

***

### Technical Notes
*   **Built with:** HTML5, CSS3, and Vanilla JavaScript.
*   **Dependencies:** None. This tool is completely framework-free.
*   **Compatibility:** Standard WhatsApp export format.
# WhatsApp Chat Viewer

**WhatsApp Chat Viewer** is a high-performance, privacy-focused, client-side web tool that converts your exported WhatsApp `.txt` chat logs into a beautiful, interactive, and searchable conversation interface.

## 🚀 Key Features
*   **Privacy First:** Everything runs locally in your browser. No data is ever uploaded to a server.
*   **WhatsApp Styling:** Features a familiar bubble-style layout, auto-detected themes, and responsive design.
*   **Interactive Search & Filter:** Search through your history in real-time. Use "Filter Mode" to hide irrelevant messages or "Highlight Mode" to find key information.
*   **Date-Based Navigation:** 
    *   **Filter by Date:** Quickly jump to messages from a specific day.
    *   **Group by Date:** Toggle a view that sorts messages under organized date headers.
*   **Dark Mode:** A seamless light/dark mode toggle that persists even in your downloaded exports.
*   **Offline-Ready Exports:** Click "Download" to save a permanent, fully-functional HTML file of your conversation.

---

## 📋 Instructions

### 1. Export your WhatsApp Chat
1. Open the specific WhatsApp conversation on your phone.
2. Tap the **three dots** (menu) > **More** > **Export chat**.
3. Choose **Without Media** (to ensure compatibility, unless you are placing your media files in the same folder).
4. Save the resulting `.txt` file to your computer.

### 2. Using the Tool
1. Open the `index.html` file in any modern web browser (Chrome, Firefox, Edge, or Safari).
2. Click **"Choose File"** and select your exported WhatsApp `.txt` file.
3. The tool will automatically use the **filename** as your conversation title.
4. Use the **Toolbar** at the top to search, filter by date, or group messages by date.
5. Click the **"🌙" icon** to switch between light and dark modes.

### 3. Saving your Chat
1. Once you are satisfied with your view, click the **"💾 Download"** button located at the bottom-right of the screen.
2. This generates a standalone HTML file containing your entire conversation, styling, and your chosen theme. You can open this file in any browser at any time without needing the original `.txt` file.

---

## 🔮 Future Development Roadmap
We are continuously working to make this tool even better. Planned features include:

*   **Statistics Dashboard:** Visualizing chat activity, most active participants, and peak conversation times using charts.
*   **Media Gallery:** Dedicated view to extract and display all images/videos/audio shared in the chat.
*   **Drag-and-Drop Import:** Allowing users to drag any chat file directly onto the window to begin parsing.
*   **Improved Parsing:** Handling complex, non-standard chat formats (e.g., exported from different messaging apps).
*   **Web Workers:** Utilizing background processing to keep the UI smooth even with massive (50MB+) chat files.

---

## ⚠️ Troubleshooting
*   **Browser Compatibility:** For the best experience, please ensure your browser is up to date.
*   **File Format:** This tool expects the standard WhatsApp export format (`DD/MM/YYYY, HH:mm - Name: Message`). If your file is not in this format, it may fail to parse.
*   **Privacy:** Since this tool runs locally, you can safely disconnect your internet while using it for complete peace of mind.

---

*Built with ❤️ using HTML5, CSS3, and Vanilla JavaScript.*
# Privacy Notes 🔒

A secure, client-side sticky notes application that encrypts your private thoughts right in your browser.

## 🚀 Features
-   **Client-Side Encryption**: Your notes are encrypted using AES-GCM before they are ever saved.
-   **Zero Knowledge**: Passwords are never stored. Only you can unlock your notes.
-   **Rich Text Editor**: Format your notes with Bold, Italic, Highlight, and more.
-   **Secure Deletion**: Notes cannot be deleted without the password, preventing accidental or unauthorized removal.
-   **Single File**: The entire app runs from a single HTML file.

## 🛠️ Tech Stack
-   **HTML5 / Vanilla JavaScript**: No frameworks, no build steps.
-   **Tailwind CSS**: For a modern, responsive, and premium UI.
-   **Web Crypto API**: Native browser security standards (AES-GCM, PBKDF2).

## 📖 How to Use
1.  **Open**: Double-click `index.html` to open it in Chrome, Edge, Firefox, or Safari.
2.  **Create**: Click the + button, write your note.
3.  **Secure**: Click Save and set a password.
4.  **Access**: Click any note in the list and enter its password to view or edit.

## 📋 Requirements
-   Modern Web Browser (Chrome, Edge, Firefox, Safari).
-   Internet Connection (Required for loading Fonts and Styles via CDN).

## 📄 Documentation
For detailed technical specifications, architecture, and business rules, please refer to the [Functional Specification](FUNCTIONAL_SPEC.md).

---
*Created by Antigravity*

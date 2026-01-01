# Privacy Notes - Functional Specification

**Version:** 1.0
**Date:** January 1, 2026
**Author:** Antigravity (AI Assistant)

## 1. Executive Summary
Privacy Notes is a secure, client-side web application designed for storing sensitive text data. It operates entirely within the browser (`index.html`), using `localStorage` for persistence and the Web Crypto API (AES-GCM) for encryption. No data is ever sent to a server.

## 2. Technical Architecture

### 2.1 Stack
-   **Markup**: HTML5 (Single File).
-   **Styling**: Tailwind CSS (CDN) + Custom CSS for specific editor behaviors.
-   **Logic**: Vanilla JavaScript (ES6+).
-   **Icons**: FontAwesome 6 (CDN).
-   **Storage**: Browser `localStorage`.
-   **Encryption**: `window.crypto.subtle`.

### 2.2 Data Structure
Notes are stored in `localStorage` under the key `privacy_notes_db_v1` as a JSON stringified array of `Note` objects:

```typescript
interface Note {
  id: string;              // UUID v4
  title: string;           // Unencrypted, visible in sidebar
  timestamp: number;       // Unix timestamp of last modification
  encryptedData: {
    salt: number[];        // 16-byte random salt for PBKDF2
    iv: number[];          // 12-byte random IV for AES-GCM
    content: number[];     // The encrypted ciphertext (Uint8Array -> Array)
  }
}
```

### 2.3 Cryptography (Business Rules)
-   **Algorithm**: AES-GCM (256-bit).
-   **Key Derivation**: PBKDF2
    -   *Hash*: SHA-256
    -   *Iterations*: 100,000
    -   *Salt*: Unique 16-byte random value per encryption event.
-   **IV**: Unique 12-byte random value per encryption event.
-   **Security Model**:
    -   Passwords are **never stored**.
    -   Decryption is only possible if the user provides the exact password used for encryption.
    -   Different notes can have different passwords.
    -   Updating a note re-encrypts the content with a new Salt and IV (and potentially a new password if changed).

## 3. UI/UX Rules & Specifications

### 3.1 Sidebar (Listing)
-   **Layout**: Fixed width (`w-80`), scrollable.
-   **Ordering**: Most recently modified notes appear at the top.
-   **Item Display**:
    -   Shows Title (truncated).
    -   Shows Date.
    -   Shows "Encrypted" badge.
-   **Delete Button**:
    -   **Visibility**: Visible only on **hover** of the note item (using `opacity-0 group-hover:opacity-100`).
    -   **Style**: Rounded square (`rounded-lg`), Red hover effect.
    -   **Action**: Triggers "Confirm Delete" modal.

### 3.2 Editor Area
-   **State**: Hidden by default (Empty State). Shown when a note is selected/created.
-   **Rich Text**:
    -   Uses `contenteditable`.
    -   **Toolbar**: Top bar with icons for Bold, Italic, Underline, Strikethrough, Highlight.
    -   **State Tracking**: Toolbar buttons light up (active state) when the cursor is placed inside text with that format.
    -   **Focus Behavior**: Toolbar dims `opacity-50` when the editor loses focus, highlighting that formatting actions apply to the editor.
-   **Inputs**: Title (Plain Text), Body (Rich Text).

### 3.3 Security Modal (Password Dialog)
-   **Trigger**: Opening a note, Saving a new note, Deleting a note.
-   **Modes**:
    -   **Primary (Blue)**: Used for View/Edit/Save. Icon is a Lock.
    -   **Danger (Red)**: Used for Delete. Icon is a Warning Triangle. Button text is "Confirm Delete".
-   **Fields**:
    -   Password Input (with Toggle Eye Icon).
    -   Submit Button ("Unlock", "Encrypt & Save", "Confirm Delete").
    -   Cancel Button.
-   **Logic**:
    -   Autofocuses input on open.
    -   Enter key submits.
    -   **Validation**: Empty password is not allowed. Toasts error if empty.

### 3.4 Feedback System (Toasts)
-   **Location**: Top Right, fixed position.
-   **Types**:
    -   **Success (Green)**: "Note saved securely!", "Note deleted successfully".
    -   **Error (Red)**: "Incorrect Password!", "Password is required".
    -   **Info (Blue)**: General info (if needed).
-   **Behavior**: Slides in (`translate-x`), stays for 3s, fades out.

## 4. Workflows

### 4.1 Create Note
1.  Click "Create Application Note".
2.  Editor opens with empty fields.
3.  User fills Title and Content.
4.  User clicks "Save Note".
5.  **Modal**: "Set a password for this note".
6.  User enters password -> **Encrypt** -> **Save to LocalStorage**.
7.  Success Toast.

### 4.2 View Note
1.  User clicks Note in Sidebar.
2.  **Modal**: "Enter password for [Title]".
3.  User enters password.
    -   *Incorrect*: Error Toast, Modal stays.
    -   *Correct*: Modal closes, Content Decrypted, Editor populated.

### 4.3 Delete Note
1.  User hovers Note -> Clicks Trash Icon.
2.  **Modal (Danger)**: "Delete [Title]?" / "Enter password to delete note".
3.  User enters password.
    -   *Incorrect*: Error Toast "Incorrect Password! Cannot delete." (Security measure: prevents unauthorized deletion).
    -   *Correct*: Note removed from Storage, User returned to Empty State (if that note was open). success Toast.

## 5. Deployment
-   **Single File**: The entire application lives in `index.html`.
-   **Dependencies**: Requires Internet connection for CDNs (Tailwind, FontAwesome, Google Fonts).

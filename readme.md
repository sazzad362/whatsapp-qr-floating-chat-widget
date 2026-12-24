# Floating WhatsApp Support Widget (HTML / CSS / JS)

A lightweight, responsive, zero-dependency floating WhatsApp support widget with a dynamically generated QR code, direct WhatsApp app/web launch buttons, and crisp Bengali typography. Styled with the official WhatsApp brand green (`#25D366`).

## Live Preview

**[Live Demo](https://sazzad362.github.io/whatsapp-qr-floating-chat-widget/)**

## Features

- **Zero Dependencies:** Pure HTML, CSS, and vanilla JavaScript in a single file.
- **Official WhatsApp Brand Styling:** Uses WhatsApp's default `#25D366` green with smooth hover and open/close transitions.
- **Dynamic QR Code:** Automatically generates a scannable QR code linked to your phone number and pre-filled message.
- **Dual Launch Options:** Includes direct buttons for both the **WhatsApp App** (`wa.me`) and **WhatsApp Web** (`web.whatsapp.com`).
- **Accessible & User-Friendly:** Closes automatically when clicking outside the widget or pressing the `Escape` key.
- **Bengali Typography Ready:** Uses the [Hind Siliguri](https://fonts.google.com/specimen/Hind+Siliguri) Google Font for clean Bengali rendering.

## Quick Start

1. Download or copy `index.html` into your project.
2. Open the file and locate the configuration block inside the `<script>` tag:

```javascript
// ===== CONFIGURATION =====
const WHATSAPP_NUMBER = "YOUR_NUMBER"; // Include country code without '+' or spaces
const DEFAULT_MESSAGE = "Your default message";
// =========================
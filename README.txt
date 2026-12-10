SteelFlow Pro — Offline Android PWA Package
===========================================

Contents:
- index.html               : Complete zero-dependency app (Dashboard, 8-Stage Jobs, Stock, GST POs & Vendors, Toolkit)
- manifest.json            : Web App Manifest for full-screen standalone Android install
- sw.js                    : Offline-first Service Worker (works in airplane mode after first load)
- icons/icon-192.png       : Standard launcher icon (192x192)
- icons/icon-512.png       : High-res splash/launcher icon (512x512)
- icons/icon-maskable-512.png : Android adaptive maskable icon

How to Install as a Full-Screen Offline Android App:
1. Extract this ZIP file into a folder named 'steelflow-pro'.
2. Host the extracted folder on a free HTTPS static host:
   - Easiest: Go to https://app.netlify.com/drop and drag-and-drop the extracted 'steelflow-pro' folder.
   - Alternative: Upload the files to a GitHub repository and enable GitHub Pages.
3. Open your new HTTPS URL in Google Chrome on Android.
4. Tap the in-app "Install App" button (or tap Chrome menu ⋮ -> "Install app").
5. SteelFlow Pro installs to your app drawer and home screen with no address bar and full offline support.

Data Privacy & Backups:
- All jobs, stock records, movement logs, purchase orders, and vendors are stored locally on your device (localStorage).
- Use Toolkit -> Data Backup & Settings -> "Export JSON Backup" regularly to save a copy to Drive or WhatsApp.

# Privacy Policy for FlowPill

**Effective Date:** December 29, 2026

**FlowPill** ("the Application") is a commercial Windows desktop utility developed by **MrKalita** and distributed through the Microsoft Store (`Store ID: 9PG3FMKTRKQM`). Your privacy is protected by design.

---

### 1. Zero Data Collection, No Servers & No Telemetry
FlowPill operates locally on your Windows PC:
- The Application has **no backend servers**, **no user accounts**, **no third-party analytics**, and **no advertisements**.
- FlowPill does not collect, log, sell, or transmit any personal data, keystrokes, clipboard contents, notifications, files, usage telemetry, crash dumps, or device identifiers over the internet.

### 2. Local On-Device Data Processing
- **Notifications (`userNotificationListener`)**: Active Windows notifications and Phone Link alerts (app name, icon, title, and body) are read strictly in memory (RAM) solely to display them in the floating pill and allow you to dismiss them. **Notification text is never written to disk, settings files, or logs.**
- **Clipboard History**: Copied text snippets and image thumbnails are retained locally for **12 hours** (or until unpinned) in an encrypted file (`clipboard_history.dat`) protected per Windows user via the **Windows Data Protection API (DPAPI)** so history persists across restarts without ever leaving your PC. Items marked by apps or password managers using standard Windows exclusion formats (`ExcludeClipboardContentFromMonitorProcessing`, `CanIncludeInClipboardHistory = 0`, `Clipboard Viewer Ignore`) are automatically skipped.
- **Offline Drop Zone, File Shelf & Screen OCR**: File compressions, merges, conversions, and Screen OCR snips execute **100% offline** on your device using Windows OCR and local processing. Original files are never modified or overwritten.
- **System Monitor**: CPU, GPU, RAM, and storage drive usage metrics are read directly from local Windows system APIs and never stored or transmitted.
- **Settings & Store Licensing**: Preferences (`settings.json`) and local Store entitlement cache (`entitlement.dat`, encrypted via DPAPI) remain strictly inside your Windows user local app data folder. Free trial and purchase verification use the official Microsoft `Windows.Services.Store` API handled by Windows and Microsoft Store.

### 3. Contact & Support
For privacy questions, feedback, or support inquiries, please open an issue on the [FlowPill GitHub Support Page](https://github.com/Mrkalitaa/FlowPill/issues) or use the publisher contact listed on the [FlowPill Microsoft Store page](https://apps.microsoft.com/detail/9PG3FMKTRKQM).

# PosiCalc Pro — Setup Guide
**by ELZ FX**

---

## Files
```
index.html    ← Main app
manifest.json ← PWA manifest (for install)
sw.js         ← Service worker (offline support)
icon-192.png  ← App icon 192×192 (add your own)
icon-512.png  ← App icon 512×512 (add your own)
```

---

## To Make It Installable on Android

### Option 1 — Host on a Server (Recommended)
1. Upload all files to any web host (Netlify, Vercel, GitHub Pages, etc.)
2. Make sure it's served over **HTTPS** (required for PWA install)
3. Open the URL in **Chrome for Android**
4. Chrome will show an **"Add to Home screen"** banner automatically
5. Tap **Install** → app appears on home screen like a native app

### Option 2 — Local Network (for testing)
1. Run a simple local server:
   ```bash
   # Python
   python3 -m http.server 8080

   # Node
   npx serve .
   ```
2. On Android, open Chrome and go to `http://YOUR_PC_IP:8080`
3. Tap the 3-dot menu → "Add to Home screen"

### Option 3 — Free Hosting (Netlify)
1. Go to netlify.com → drag the whole folder into the deploy zone
2. You get a free HTTPS URL instantly
3. Open it on Android Chrome → install prompt appears

---

## App Icons
Replace `icon-192.png` and `icon-512.png` with your own logo images.
They must be:
- Square PNG files
- 192×192px and 512×512px
- Transparent or solid background

---

## Features
- ✅ Multi-account position sizing
- ✅ $ or % risk per account
- ✅ Live calculation as you type
- ✅ Trading fee factored in
- ✅ Group lot aggregation
- ✅ Calculation history (last 50)
- ✅ Tap lot to copy
- ✅ Offline capable (after first load)
- ✅ Android/iOS installable (PWA)

---

## Data Storage
All data is stored in **localStorage** on the device.
No server, no account, fully private.

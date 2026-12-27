# Leveltrue Digital Business Card — Premium Edition

Static HTML/CSS/JavaScript project. No backend, database, build step or server subscription required.

## Personalise
Edit only the `CARD_CONFIG` object at the top of `app.js`. Replace `assets/photo-placeholder.svg` with a client's photo and update the `photo` path.

## Publish free
1. Create a public GitHub repository.
2. Upload `index.html`, `styles.css`, `app.js` and the `assets` folder to its root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then save.
5. Open the published HTTPS URL. The QR code will encode that URL.

## 100 client profiles
For 100 individual cards, use one repository with 100 profile folders or generated static HTML pages and one shared stylesheet/script. The current ZIP is the polished single-profile template.

## NFC
Write the published HTTPS URL to an NFC tag using an NFC-writing app. This site does not write NFC tags itself.

## Notes
- QR generation loads QRCode.js from cdnjs, so first load of the QR library requires internet access.
- Empty contact fields are hidden automatically.
- The demo phone, email, WhatsApp and website values are blank; populate them in `CARD_CONFIG` before client delivery.
- vCard and QR files are generated locally in the browser.

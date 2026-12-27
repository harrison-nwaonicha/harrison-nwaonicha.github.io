# Leveltrue Digital Business Card

A mobile-first, static digital business card. It uses only HTML, CSS and vanilla JavaScript. There is no backend, database, build step or account requirement.

## Preview locally
Open `index.html` in a browser. The profile, contact actions, services, social links and vCard download work locally. The QR code is generated after the page is published at an `http(s)` URL.

## Personalise for a client
Open `app.js` and edit only the clearly marked `CARD_CONFIG` object at the very top.

- `photo`: replace `assets/photo-placeholder.svg` with a client photo, e.g. `assets/client-photo.jpg`.
- `phone`: use an international format such as `+447700900123`.
- `whatsapp`: use international digits only, e.g. `447700900123`.
- `email`, `website`, `linkedin`, `instagram`: enter the relevant details. Website/social URLs can be entered with or without `https://`.
- `services`: add `{ name: "Service name", price: "£99" }` entries. Leave `price` blank to omit it.
- `brand`: change the navy and teal hex values.

Empty phone/email/WhatsApp/website fields are intentionally omitted from the page. Add them to `CARD_CONFIG` to show those buttons.

## Publish free with GitHub Pages
1. Create a new public GitHub repository, e.g. `leveltrue-digital-card`.
2. Upload `index.html`, `styles.css`, `app.js`, `README.md` and the `assets` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS URL on a phone.
7. The QR code on the page will encode that published page URL. Download it using **Download QR code**.

For a client card, duplicate the repository or copy the project into a new repository, then edit only `CARD_CONFIG` and replace the photo asset.

## NFC
This site is NFC-ready in the practical sense that its public HTTPS URL can be written to an NFC tag using a phone's NFC-writing app. The website itself does not program NFC tags. Write the GitHub Pages URL to the tag; tapping it opens the card in the phone browser.

## Notes
- The QR generator uses the QRCode.js browser library from cdnjs. The page itself is static; QR generation requires an internet connection to load that library.
- The vCard is generated in the browser and downloaded as a `.vcf` file. Some contact apps may display social-profile fields differently, depending on the device.
- Native share is used where supported. Otherwise the app copies the link when clipboard access is available, with a manual-copy fallback.
- This project contains demo contact details. Add real contact details before giving the card to a client.

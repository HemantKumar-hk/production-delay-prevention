# Production Delay Prevention Website

A responsive, single-page website for a manufacturing-focused AI automation lead magnet.

## Features
- Responsive landing page and industrial-tech visual style
- Interactive production delay checklist with instant scoring
- Print-friendly checklist (browser Print → Save as PDF)
- Assessment form that prepares a WhatsApp message, email, or local text file
- No build tools or external dependencies required

## Configure before publishing
Open `index.html` and update the two constants near the end of the file:

```js
const WHATSAPP_NUMBER = "919876543210"; // digits only, include country code
const CONTACT_EMAIL = "hello@example.com";
```

Add your real business name, contact details, privacy information, and any required legal notices. The current form does not store submissions on a server. To capture leads centrally, connect a form backend or CRM.

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. After GitHub finishes publishing, the site URL will appear in Settings → Pages.

The website uses sample dashboard figures only as illustrative UI; they are not customer results or performance claims.

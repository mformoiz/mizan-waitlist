# Mizan (ميزان) — bilingual waitlist landing page

Static, standalone landing page for the Mizan Arabic-first iPhone calorie tracker.
Live: https://mformoiz.github.io/mizan-waitlist/

- Arabic (RTL) by default, with an English toggle (top of page). The choice is remembered in the browser.
- One form: free TestFlight waitlist plus 3 quick qualification questions (current calorie app, most important feature, willingness to pay SAR 79/year), answered with 1-tap pill buttons. No payment and no card details are collected anywhere.
- No build step, no dependencies other than Google Fonts.

## Files
- index.html — the whole site (HTML + CSS + JS in one file).
- .nojekyll — tells GitHub Pages to serve files as-is.

## Connecting lead capture
Open index.html and find the MIZAN_CONFIG object near the top of the <script> block:

    const MIZAN_CONFIG = {
      formEndpoint: "",
      whatsappNumber: ""
    };

**Option A — WhatsApp button.** Set whatsappNumber to your WhatsApp number in international format, digits only (country code first, no "+", spaces or leading zero), e.g. "9665XXXXXXXX". After submitting, visitors see a one-tap button that opens WhatsApp with a prefilled message (in their language) containing their name, contact, and their 3 answers.

**Option B — form endpoint / webhook.** Set formEndpoint to a URL that accepts a JSON POST. Every submission is then sent automatically as JSON:

    { "type": "waitlist", "name": "...", "contact": "...", "currentApp": "...", "topFeature": "...", "willingnessToPay": "...", "language": "ar" | "en", "pageLanguage": "ar" | "en", "source": "mizan-waitlist-pages", "submittedAt": "ISO date" }

Answer keys:
- currentApp: myfitnesspal, kilo, calo_meal_plan, none_gave_up, other
- topFeature: free_barcode_scanner, saudi_gulf_food_accuracy, fast_2tap_arabic_logging, no_ads_private_icloud
- willingnessToPay: yes_definitely, maybe_after_free_trial, free_only

The same three answers are stored in localStorage and included (as readable labels in the visitor's language) in the prefilled WhatsApp message.

- **Formspree:** create a form, then use its endpoint, e.g. "https://formspree.io/f/xxxxxxx".
- **Google Sheets via Apps Script:** create a Sheet, open Extensions → Apps Script, paste a doPost(e) that appends JSON.parse(e.postData.contents) as a row, then Deploy → New deployment → Web app (execute as you, access: anyone). Use the /exec URL as formEndpoint.
- **Google Forms:** Google Forms does not accept JSON posts cleanly; use the Apps Script route above instead, or rely on the WhatsApp button.

Both options can be enabled together. Until either is configured, submissions are saved only in the visitor's own browser (localStorage key mizan_leads_v1) and the visitor still sees a confirmation — so connect one of the options before driving traffic.

## Local preview

    python3 -m http.server 8000
    # open http://localhost:8000

## Deploy
Push to the main branch; GitHub Pages serves the root (/).

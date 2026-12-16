# Infosedia website

`website/` is what you upload. `source/` is only for editing, so do not upload it.

## Go live (cPanel)
1. Turn on SSL (AutoSSL) for infosedia.com and www.infosedia.com.
2. cPanel > File Manager > public_html. Back up anything already there.
3. Upload the **contents** of `website/` (turn on "Show hidden files" so `.htaccess` is included).
4. Visit https://www.infosedia.com and submit the sitemap (/sitemap.xml) in Google Search Console.

## Switch on the contact form
1. At https://web3forms.com, request an access key using info@infosedia.com.
2. Paste it into `website/assets/js/config.js` as `web3formsKey`. (The key is visible to visitors by design.)
3. In Web3Forms settings, restrict the key to your domain if your plan offers it.
4. Send a test enquiry and check the inbox and spam folder.
Spam protection: a hidden honeypot field. Add Web3Forms captcha if spam gets through.

## Social links
Add your profile URLs in `config.js`. Icons stay hidden until you do.

## Edit content
Small change: open the page's .html file and edit the text.
Change across many pages: edit `source/` and rebuild (needs Python 3 and Pillow):

    cd source && python3 build.py

| What | File |
|---|---|
| Phone, email, map, domain, WhatsApp message | top of `build.py` |
| Service pages | `src/services.py` |
| Prices, blog, sample projects, FAQs | `src/content.py` |
| Home, About, legal pages | `build.py` |

Rebuilding overwrites the .html files, so make changes in one place or the other.
The phone number also appears in `assets/js/main.js` (form error message) and in some descriptions in `build.py`.
Styles and scripts: edit `assets/css/style.css` or `assets/js/main.js`, then minify:

    npx esbuild assets/css/style.css --minify --outfile=assets/css/style.min.css
    npx esbuild assets/js/main.js --minify --outfile=assets/js/main.min.js

## Before you publish
- [ ] **Confirm every price.** They are proposals, not your rates (`src/content.py`, PRICING).
- [ ] Confirm the service promises (reports, reviews, revision rounds, "accounts in your name") match how you work.
- [ ] Replace the three testimonial placeholders with verified reviews and ratings, or remove the section.
- [ ] Replace the sample projects and artwork with real ones. Sample case studies are set to noindex; when real, remove `index=False` in `build.py`.
- [ ] Have the privacy policy and terms reviewed.
- [ ] Add your written street address and opening hours (and to the business schema, `ORG` in `build.py`).
- [ ] Confirm you control infosedia.com and that info@infosedia.com receives mail.
- [ ] Test the form, WhatsApp and call buttons on a real phone.

## Notes
- "About Infosedia" and "About Us" are one page (about.html) to avoid duplicate content.
- Tested in Chromium at 360, 768, 1024 and 1366 px. Not tested: Safari, Firefox, live Web3Forms delivery, real WhatsApp, live page speed.
- Fonts: Outfit and Figtree (SIL Open Font License), hosted with the site. Icons: Lucide (ISC), Simple Icons (CC0).

# Prompt: Build the Ric Computers website (exact specification)

You are building a small, real, static website for a computer and laptop shop. Follow this specification exactly. Do not add frameworks, build tools, or a backend. Output complete files I can drag into Netlify.

## 1. Business
- Name: Ric Computers (full: "Ric Computers and Laptop Shop")
- Location: near Yaya Centre, Kilimani, Nairobi, Kenya
- WhatsApp / phone: +254 740 748485 (store as 254740748485)
- Hours: Mon, Tue, Thu, Fri 7:00 AM to 7:30 PM; Wed 7:30 AM to 7:30 PM; Sat 10:00 AM to 7:00 PM; Sun closed
- Currency: Kenya shillings, shown as "KES 52,000" (use toLocaleString("en-KE"))

## 2. Files to output
- `index.html`: the public site (all CSS and JS inline, no external libraries or fonts)
- `data.json`: all shop details and products
- `admin.html`: an editing page (noindex)
- `images/`: folder for photos (empty)
- `README.txt`: Netlify deployment and update steps

## 3. data.json schema and starting content
```json
{
 "shop": {
  "name": "Ric Computers",
  "tagline": "Laptops and accessories you can trust, in Kilimani.",
  "intro": "Browse our laptops with clear prices in KES, then message us on WhatsApp to confirm stock and collect at the shop.",
  "whatsapp": "254740748485",
  "phone": "+254 740 748485",
  "address": "Near Yaya Centre, Kilimani, Nairobi",
  "map": "Ric Computers and Laptop shop Yaya Centre Nairobi",
  "hours": "Mon, Tue, Thu, Fri: 7:00 AM to 7:30 PM\nWed: 7:30 AM to 7:30 PM\nSat: 10:00 AM to 7:00 PM\nSun: Closed",
  "notes": "Ask us about warranty on any product before you buy.",
  "heroImage": ""
 },
 "products": [
  {"name":"Laptop 1 (replace name)","cat":"Laptops","cond":"New","spec":"Add specs here","price":0,"stock":true,"img":"images/laptop1.jpg"},
  {"name":"Laptop 2 (replace name)","cat":"Laptops","cond":"New","spec":"Add specs here","price":0,"stock":true,"img":"images/laptop2.jpg"}
 ]
}
```
`cond` is one of New, Refurbished, Used. `img` and `heroImage` are optional relative paths.

## 4. Public page (index.html)
Load `data.json` with `fetch("data.json", {cache:"no-cache"})` and render everything from it. If loading fails, show: "Could not load the product list. If you opened this file straight from your computer, upload the folder to Netlify or run a local web server."

Layout, top to bottom:
1. **Header**: shop name on the left; links "Shop" and "Visit us" on the right.
2. **Hero**: headline (`tagline`), paragraph (`intro`), green "Chat on WhatsApp" button. If `heroImage` is set, use it as a cover background with a 55% black overlay, white text, 64px/24px padding and rounded corners.
3. **Shop**: search box ("Search products", filters by name and specs as you type, keeps focus); category chips generated from the products ("All" first); product grid.
4. **Product card**: image area (the photo if `img` exists, otherwise an emoji: 💻 for categories containing "lap", 📱 for "phone", 🔌 otherwise); condition tag (adds " · Sold out" when `stock` is false, and the card is shown at 60% opacity); name; specs; price; green "Ask on WhatsApp" button opening in a new tab.
5. **Visit us**: three boxes: Location (address and "Open in Google Maps" link to `https://www.google.com/maps/search/?api=1&query=` plus the encoded `map` text); Opening hours (preserve line breaks); Contact (phone, "Tap to call" `tel:` link, and `notes` if present).
6. **Footer**: "© [shop name]".
7. **Floating WhatsApp button**: fixed bottom-right, green pill labelled "WhatsApp us".

WhatsApp behaviour:
- Link format: `https://wa.me/<number>?text=<encodeURIComponent(message)>`
- Normalise the number: strip non-digits; if it starts with 0, replace that 0 with 254.
- Product message: `Hi [shop], I’m interested in the [product] (KES [price]). Is it available?`
- General messages: `Hi [shop], I saw your website and would like to ask about a product.` (hero) and `Hi [shop], I saw your website and have a question.` (floating button)

Security: escape all text taken from data.json before inserting it into HTML.

## 5. Design
- System font stack, line-height 1.5, content max-width 1040px, 16px side padding.
- Product grid: `repeat(auto-fill, minmax(230px, 1fr))`, 14px gap, 14px radius cards.
- Light colours: bg #f7f8fa, card #ffffff, text #111827, muted #5b6472, line #e3e6ec, brand #0f62fe, tag #eef3ff, WhatsApp green #128c4a.
- Dark mode via `prefers-color-scheme`: bg #0e1116, card #171b22, text #eef1f6, muted #9aa4b2, line #2a303a, brand #6ea0ff, tag #1c2740, WhatsApp green #2bb673.
- Mobile first; must be fast on slow mobile data.

## 6. SEO
- `<title>`: "Ric Computers and Laptop Shop | Kilimani, Nairobi"
- Meta description: "Laptops and computer accessories near Yaya Centre, Kilimani, Nairobi. See prices in KES and order on WhatsApp."
- Open Graph title and description.
- JSON-LD `ComputerStore` with name "Ric Computers and Laptop Shop", telephone +254740748485, address (Near Yaya Centre, Kilimani; Nairobi; KE).

## 7. Google Search Console verification
**GOOGLE_VERIFICATION_CODE: [PASTE THE CODE FROM GOOGLE HERE]**

- The code is unique to the shop owner's Google account. Do not invent one. If the line above still says PASTE, leave a commented placeholder in `<head>` and tell me it is missing.
- When I give you the code, output this tag inside `<head>` of `index.html`, with my code as the content value:
  `<meta name="google-site-verification" content="CODE_HERE">`
- How I get the code: Search Console > Add property > "URL prefix" with the live address (e.g. https://riccomputers.co.ke) > "HTML tag" method > copy the content value. After deploying the file, click Verify.
- Alternative once the domain is connected: add the property as a "Domain" and verify with the DNS TXT record Google provides at the domain registrar. That needs no change to the files.

## 8. Admin page (admin.html)
- `<meta name="robots" content="noindex">`
- Loads `data.json` and shows editable fields for every `shop` value (multi-line boxes for intro, hours and notes; the WhatsApp number box says e.g. 0740 748485; the heroImage box says "Background photo file, e.g. images/hero.jpg (leave empty for none)").
- A products table with fields for name, category, condition (dropdown), specs, price, photo file, an "In stock" checkbox, and a Delete button (with confirmation). A "+ Add product" button.
- A "Download data.json" button that saves the edited data as `data.json`. No server, no login.
- Short instructions at the top: download, replace data.json in the site folder, upload the whole folder to Netlify.

## 9. README.txt
Steps: sign up at app.netlify.com; "Deploy manually"; drag the whole site folder; add a custom domain under Domain settings. To update products: open /admin.html, edit, download data.json, replace it in the folder, drag the whole folder to Netlify again (never only data.json, because a manual deploy replaces the whole site). Photos go in `images/`, about 800px wide, referenced like `images/hp15.jpg`.

## 10. Acceptance checklist
- [ ] Works with no internet access to third-party services (no CDNs).
- [ ] Adding a product with a new category creates a new filter chip automatically.
- [ ] Search and chips work together; search keeps keyboard focus while typing.
- [ ] WhatsApp links open the correct number with the correct pre-filled message.
- [ ] A product with `stock:false` shows "Sold out" and appears faded.
- [ ] Renders correctly on a 360px-wide phone and in dark mode.
- [ ] The Search Console tag, if a code was supplied, is inside `<head>`.

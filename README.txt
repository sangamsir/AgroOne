ArogyaOne VIP Multipage Demo
============================

Pages:
- index.html — premium storefront home
- shop.html — searchable/category-filtered catalog
- product.html — product detail page (query string ?id=1)
- cart.html — cart, delivery eligibility, COD/UPI QR checkout, WhatsApp order handoff
- account.html — local demo order history
- admin.html — demo admin dashboard

WhatsApp order destination: 9335952611
Store location label: MGFC+9G6 Gahni, Uttar Pradesh
Delivery fee: ₹70+ free; below ₹70 = ₹30
Delivery area: 10 KM radius; GPS requires HTTPS + browser permission.
PIN code check: admin allow-list only (not exact distance geocoding).
UPI QR: embedded from the supplied QR image. Always test scan and recipient details before public launch.
Admin demo password: ArogyaDemo@2026

Brand attribution shown on the site: Demo concept/showcase by Sangam.

IMPORTANT LIMITATIONS:
This is a client-side demo. HTML/CSS/JS are embedded per page. Browser localStorage is not a shared database.
The demo admin password is visible in source and is not secure. No real authentication, backend, inventory sync,
server-side order management, payment gateway, automated payment verification, SMS, file upload, or delivery
dispatch is connected. UPI screenshot/UTR must be independently verified by the store. Screenshot must be
manually attached in WhatsApp chat; browser cannot attach it automatically from this flow.
Before real pharmacy use, comply with applicable Indian licensing, drug-sale, pharmacist, prescription,
privacy, consumer-protection and payment requirements. Demo product data/prices are placeholders.

VIP polish update: replaced decorative emoji product/category visuals with a consistent inline SVG stroke-icon system. No external icon library required.

PRODUCT PHOTOS UPDATE
- Admin > Products now has an image upload field with preview.
- Uploaded images are resized/compressed in the browser and stored as base64 in localStorage.
- Four demo catalogue items include illustrative third-party product image URLs (thermometer, first-aid kit, hand sanitizer, BP monitor). These are for demo preview only; image hosting/licensing and hotlink availability are not guaranteed. Replace with product photos you own or have permission to use before publishing.
- Browser localStorage has limited capacity. Many large product photos may fill it; production needs backend/object storage.

MENU FIX: Fixed a JavaScript syntax error in the product-upload handler that prevented the whole script (including the hamburger menu) from running. Rebuilt mobile drawer with animated slide-in, dimmed/blurred backdrop, close button, Escape-key close, and tap-to-navigate close behavior.

PRODUCT CARD / ADMIN DETAILS UPDATE
- Product cards now use a consistent fixed-height image viewport with object-fit: contain, so portrait, landscape, square, and unusually shaped uploads remain fully visible without distorting or cropping.
- Every card shows category, prominent product name, short description, price, and actions in a stable content area.
- Admin product form now requires product details/description in addition to name and price; icon-key field removed from the add form.
- Admin product list includes image thumbnail and description.
- All six pages updated; embedded JavaScript syntax checked.

BILINGUAL LANGUAGE UPDATE
- Added persistent English/Hindi language switch in the header on all six pages.
- English is the default language; the selection is saved in localStorage and applies across pages on the same browser.
- Product cards switch product name, category, description, tag, and action labels according to the selected language.
- Admin product creation now requires separate English and Hindi product names and descriptions, so new catalogue items can display correctly in both languages.
- Existing demo products include English descriptions.
- JavaScript syntax validated for all six HTML pages.

LANGUAGE CONSISTENCY + CART POLISH
- Expanded the English/Hindi phrase dictionary across homepage, shop, cart, account, admin, delivery and footer UI.
- Language switch now translates text nodes, placeholders, titles and aria labels, and observes dynamically inserted UI such as cart contents, delivery results and admin messages.
- Hero copy, announcement strip, search placeholder, trust cards, category sections, checkout labels, footer and empty-cart states have bilingual equivalents.
- Cart header action has a refined icon, label, count badge, spacing, rounded shape and subtle hover/press treatment.
- Existing product names/descriptions continue to use separate English and Hindi catalogue fields.
- All six embedded scripts passed Node syntax checks. Visual browser testing is still required after deployment.

CHECKOUT, UPI AND CUSTOMER ACCOUNT UPDATE
- Repaired the supplied UPI QR image embedding by moving the original supplied QR artwork to assets/sangam-upi-qr.webp and using a quoted relative image URL. Verify the QR by scanning it with a second phone before accepting real payments.
- Added an "Open UPI App" action using UPI deep link with payee VPA sangam.io@fam, payee name Sangam Chauhan, exact calculated checkout amount, INR currency, and the generated ArogyaOne order reference in the note.
- The WhatsApp order message now uses real line breaks instead of visible literal \n sequences and includes the UPI ID and payment proof reminder.
- Checkout saves the customer's name, phone, address and delivery note in localStorage and pre-fills them on the next checkout; fields remain editable.
- Rebuilt My Account with editable profile details, saved address and local order history. Saving profile details also makes them available at checkout.
- Demo limitation: customer profiles/orders are stored only in that browser/device. This is not a secure multi-device account system; real customer login, cloud-synced addresses/orders and payment verification require a backend and authentication.
- UPI ID and payee name were taken from the QR artwork supplied earlier. Confirm the beneficiary details in your UPI app before making real payments.
- All six embedded page scripts passed Node syntax checks.

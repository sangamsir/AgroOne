ArogyaOne — Location & Live Delivery Upgrade
================================================

Files:
- index.html, shop.html, product.html, cart.html, account.html, admin.html
- CSS and JavaScript remain embedded in each HTML page.

Location improvements:
- Store coordinates prefilled from the supplied Dev Medistore HTML file: 25.6732254, 82.5180206.
- Delivery radius is set to 10 KM.
- Existing blank saved store coordinates are migrated to these defaults.
- Homepage includes an embedded Google Map for the store and a Directions link using the user's supplied Google Maps short URL.
- Delivery availability modal includes a store map link.
- Customer can use browser geolocation (HTTPS + permission required); once detected, a map preview and direct Google Maps link appear.
- GPS distance is calculated from store coordinates and compared against the 10 KM radius.
- Admin settings show the prefilled coordinates and allow changing them.

Important:
- The Google Maps short URL could not be resolved independently in the web tool in this session. Coordinates were taken from the user's uploaded Dev Medistore HTML file, which already contained 25.6732254, 82.5180206. Confirm that this pin matches the short link before accepting live orders.
- Browser geolocation requires HTTPS and user permission.
- PIN delivery check remains an allow-list feature and needs valid PIN codes added in Admin settings; a PIN alone does not calculate exact distance.
- This is a front-end demo; map iframe and Google Maps links need internet access.

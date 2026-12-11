# Kokanwala Real Estate Services

Website for Kokanwala, a real estate services firm dealing in agricultural and NA land for farmhouses, warehouses and resorts.

Structure and functionality follow the Prophunt site (single page app with Home, About, Land, Services, Locations, Contact, land detail pages, enquiry and site-visit modals, filters). The theme, fonts, colours and wording are new.

## Edit content
Open `index.html` and look for the `<script>` at the bottom:
- `configData`: phone, WhatsApp, email, address, working hours
- `locationsData`: location cards
- `properties.json`: land listings (loaded by the site at runtime; edit via the admin panel below or by hand)

Images are currently the same Unsplash images used on Prophunt and are placeholders. No build step. Hosted with GitHub Pages from `main`.

## Admin panel
Open `/admin.html` on the live site, enter a GitHub **fine-grained personal access token** (single repo, *Contents: Read and write*) and add, edit or delete land listings. Photos are resized in the browser and committed to `images/`, and `properties.json` is updated. The token is kept only in the browser tab's session storage and is never stored in the repo. The page is `noindex` and not linked from the site.

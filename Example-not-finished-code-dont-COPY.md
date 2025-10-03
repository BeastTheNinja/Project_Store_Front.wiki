# Eksempel på strukturer
## JavaScript Modulstruktur
## brug ES Modules for at holde koden overskuelig og genanvendelig:

### api.js
* Håndterer alle API-kald til DummyJSON
* `Funktioner:`
* `getProducts()`
* `getCategories()`
* `getProductById(id)`
* `searchProducts(query)`

***

### view.js
* Indeholder render-funktioner til DOM:
* `renderProductCard(product)`
* `renderProductDetails(product)`
* `renderCart(cartItems)`
* `renderCategories(categories)`

***

### cart.js
*Håndterer indkøbskurv-logik:
* `Tilføj/fjern produkter`
* `Beregn samlet pris`
* `Gem og hent fra localStorage`

***

### main.js
* Entry point for appen
* `Initialiserer appen og loader data`
* `SCSS Struktur`
* `SCSS-filerne er opdelt i partials for bedre organisering:`

***


### scss/
* `_variables.scss → Farver, typografi, spacing`
* `_mixins.scss → Genbrugelige mixins (fx media queries)`
* `_header.scss → Styling af header`
* `_footer.scss → Styling af footer`
* `_product.scss → Produktkort og detaljer`
* `_cart.scss → Indkøbskurv`
* `_main.scss → Main-sektion og layout`
* style.scss → Importerer alle partials 

***

## Opsummering
### Denne struktur er kun til inspiration, men husk at din struktur skal sikre:

* Klar separation af funktioner
* Genbrugelig og vedligeholdbar kode
* Let udvidelse af funktioner

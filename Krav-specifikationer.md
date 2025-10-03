### Teknologier du skal bruge
* HTML5 til struktur
* JavaScript (ES Modules) til funktionalitet
* SCSS til styling
* DummyJSON API til produktdata: https://dummyjson.com/docs
* Figma og GitHub skal også anvendes.
* Funktioner du skal implementere

***

### Header
* Logo og webshop-navn
* Søgning (search bar)
* Indkøbskurv-ikon med antal varer

***

### Navigation
* Hovedkategorier (vælg selv, fx: Home, Car, Clothing)
* Når du holder musen over en kategori, vises en dropdown med underkategorier
* Når en underkategori vælges, vises alle produkter i den kategori i main-sektionen

***

### Main-sektion
* Ved første load vises 3 tilfældige produkter
* Produkterne vises som cards med:
* Produktnavn
* Pris
* Kort beskrivelse
* “Køb nu”-knap

***

### Produktinteraktion
* Klik på “Køb nu” → produktet tilføjes til kurven
* Klik på et produktkort → detaljeret visning i main-sektionen

***

 
### Detaljevisning
* Viser alle produktinformationer
* “Køb nu”-knap → tilføjer produktet til kurven
* 6. Indkøbskurv
* Vises i main-sektionen
* Liste over valgte produkter med:
* Thumbnail
* Kort beskrivelse
* Pris
* mulighed for at fjerne

***

 
### Samlet pris vises
* Kurven gemmes i localStorage og loades ved page load
* Ved køb:
* Sendes data til serveren
* Kurven tømmes
* Vis en “Tak for dit køb”-besked med illustration og “Handl videre”-knap

***

### Footer
* Kontaktinfo
* Adresse
* Links til handelsbetingelser og bankinfo
* Header og footer er statiske – de er altid synlige
* Responsivt Design
* Du skal lave enten:
* En adaptiv version der tilpasser sig forskellige skærmstørrelser
* Eller to versioner: én til PC og én til mobil

***

 
### Prioritér dette først:
* Udtræk og visning af produktdata via API
* Menu og navigation
* Design til storskærm

***

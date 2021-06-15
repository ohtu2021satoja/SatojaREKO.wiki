# SatojaREKO-sovellus pähkinänkuoressa

- tuottaja voi lisätä tuotteita

- tilaaja voi tilata tuotteita ja

- tuottaja ja tilaaja kohtaavat rekotilaisuuksissa


## Kehitettävät ominaisuudet tärkeysjärjestyksessä


### 1. Reko-tilaisuudet

- admin luo reko-tilaisuuksia (admin -paneeli)

- tilaisuuden oma sivu (tilaaja)

- kartasta pääsee tilaisuuden omalle sivulle (tilaaja)


### 2. Uuden tuotteen lisääminen

- Luo tuote -sivulla näkyvissä kaikki reko-tilaisuudet, mitä admin on lisännyt (tuottaja)

- luotu tuote näkyy reko-tilaisuuksien sivuilla, jonne tuote on valittu (tuottaja, tilaaja)

- luotu tuote näkyy toimittajan omat tuotteet sivulla (tuottaja)

- luodulla tuotteella on oma sivu (tuottaja, tilaaja)


### 3. Shopping Cart

- shopping cart -sivu (tilaaja)

- lisää tuotteen sivulle toiminto (esim. '+'- tai '-'-nappi tai määrä input) tuotteen ostamista varten (tilaaja)

- tilaajan tehtyä osta toiminto tuote sivulla, tuote siirtyy tilaajan omaan chopping carttiin (tilaaja)


### 4. Tilaukset (Noudot)

- tilaajan omat tilaukset sivu (tilaaja)

- tuottajan näitä tuotteita on tilattu ja nämä tilaajat ovat tilanneet näitä tuotteita (tuottaja)

- noudot aika järjestyksessä: tulevat noudot lähin nouto ajallisesti ylinnä järjestyksessä, menneet noudot aika järjestyksessä uusimmasta vanhimpaan (tuottaja)

- lisää "varaa tuotteet" -nappi shopping carttiin (tilaaja)


### 5. Profiili

- Tilaaja täyttää profiilinsa viimeistään, kun on painanut "varaa"-nappia shopping cart sivullaan (tilaaja)

- Tuottaja täyttää profiilinsa viimeistään, kun on painanut "luo tuote" -nappia "uusi tuote" -sivulla (tuottaja)

- Facebook login tila? Jos näyttää haastavalta, voisi toteuttaa email/password login (tuottaja, tilaaja)


### 6. Authentication

- Tilaaja voi kirjautua palveluun -> ensimmäinen sivu tienviitat (tilaaja)

- Tuottaja voi kirjautua palveluun -> ensimmäinen sivu tienviitat (tuottaja)


### 7. Authorisation

- Tilaaja voi muokata ja nähdä vain omia tilauksiaan (tilaaja)

- Tuottaja voi muokata vain omia tuotteita ja nähdä omat tilaukset (tuottaja)


### 8. Stailaus


### 9. Kirjautumisen uudelleenohjaus

- Tilaaja voi kirjautua palveluun -> ensimmäinen sivu: kartta (tilaaja)

- Tuottaja voi kirjautua palveluun -> ensimmäinen sivu: tilaukset (tuottaja)


### 10. Reko-tilaisuuksien valinta

- Tuottaja valitsee omat rekotilaisuutensa (tuottaja)

- Tuotteen lisäämis sivulla näkyy vain tuottajan omat reko-tilaisuudet (tuottaja)


### 11. Muuta / Mietinnässä

- Tuottaja voi perua tilauksen tai poistaa tuotteen (tuottaja)

- Tilaaja voi perua tilauksen tai ilmoittaa myöhästymisestä tjs - tuotteita voi ostaa rekotilaisuuden tuotelistasta (tilaaja)


### X. Unknown (seuraavassa sovellusversiossa)

- Tuotteiden poisto

- Web Sockets

- ajoitetut push-ilmoitukset
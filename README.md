# Kiekkovalmentaja
Suomenkielinen paikallinen PWA-prototyyppi. Ei ulkoisia riippuvuuksia.

## Käynnistys
Pura ZIP, avaa kansio terminaalissa ja suorita `python -m http.server 8000`. Avaa http://localhost:8000. Puhelimessa asennus ja offline-toiminto edellyttävät HTTPS-palvelua (localhost on poikkeus). Julkaise staattiset tiedostot HTTPS-palvelimelle ja lisää sivu kotinäyttöön selaimen valikosta.

## Testit
`node test.js` (Node.js). Algoritmien testit, ei selaimen päästä päähän -testejä.

## Rajaukset
Yksi paikallinen joukkue, ei kirjautumista eikä synkronointia. Varmuuskopioi JSON-tiedostoon. Ryhmän nimeäminen lasketaan tarjoukseksi; ryhmän myöhempi muuttaminen muuttaa laskentaa. Maalivahtilaskuri seuraa nimettyjä vuoroja, ei toteutuneita. Otteluohjelma on kaikki kaikkia vastaan, ei seurarajoituksia. Ryhmäkoot ovat enimmäismääriä; vajaalla osallistujamäärällä ryhmät jäävät vajaiksi. Testidata on kuvitteellista. Älä julkaise oikeita lasten tietoja julkisessa varmuuskopiossa.

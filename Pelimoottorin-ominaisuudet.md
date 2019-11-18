## Pelaajan ominaisuudet
Pelimoottori laskee pallon ja jokaisen pelaajan sijainnin tietyin aikavälein (esim. 10 kertaa sekunnissa).
Clientiltä saadaan jokaisen pelaajan
- tavoitevauhti
- suunta
- potkaisu, jos pelaajalla on hallussaan pallo

Pelimoottorin laskemaan uuteen sijaintiin vaikuttaa clientiltä saatavien tietojen lisäksi
- pelaajan väsymystaso ja maks. kiihtyvyys rajoittaa vauhtia
- väsymystasoon vaikuttaa tavoitevauhti
  - Kumulatiivisesti esim. 5 sek ajalta
  - Pelaaja pääsee pitkän matkan hitaammin, jos yrittää juosta liian kovaa.

## Pallon hallinta
- pallollinen pelaaja menettää pallon, jos joku toinen pelaaja koskee palloon

## Muuta
- Ei törmäyksiä
- Kentän reuna estää pelaajan liikkumisen, mutta pelaajat ei vaihda automaattisesti suuntaa
- Pallo kimpoaa reunasta (tai pysähtyy?)
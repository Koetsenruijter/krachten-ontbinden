# Hoeken en componenten – oefenen met sin, cos en tan

Een oefenapp voor natuurkunde (bovenbouw havo/vwo). Leerlingen rekenen hoeken en krachtcomponenten uit met sinus, cosinus en tangens. Ze vullen een antwoord in en krijgen direct feedback met de uitwerking, stap voor stap.

**Online:** https://koetsenruijter.github.io/krachten-ontbinden/

De app is één HTML-bestand (`index.html`) zonder installatie of account. Hij werkt in elke moderne browser, ook op een Chromebook of laptop, in lichte en donkere modus.

## Gebruik

1. Kies een niveau.
2. Bekijk de tekening: gegeven krachten staan erbij met hun grootte, het gevraagde staat er als "= ?".
3. Vul het antwoord in en klik op **Controleer** (of druk op Enter).
4. Je ziet of het goed is, de uitwerking en een tip om verder te gaan. Je krijgt de uitwerking altijd, of je antwoord nu goed of fout is. In de tekening verschijnen dan de componenten met hun waarden.

Knoppen en opties:
- **Nieuwe opdracht**: een nieuwe opgave op het gekozen niveau.
- **Uitleg**: klapt een kaart open met de werkwijze, de niveaus, SOS CAS TOA, het stappenplan en tips voor het invullen.
- **Stappenplan**: algemeen stappenplan plus een tip voor deze opgave, zonder het antwoord te verklappen.
- **Opgave overslaan**: nieuwe opgave, telt niet mee in de score.
- **Constructie tonen** (vinkje bovenaan): laat de componenten en een rechte-hoekje zien. Onder de tekening staat de rechthoekige driehoek nog een keer apart, met de hoek en bij elke zijde wat het is (S = schuin, A = aanliggend, O = overstaand). Bij de helling staan daar de hellingdriehoek en de krachtendriehoek onder elkaar, zodat je ziet dat ze gelijkvormig zijn. Bij situaties waarin de hoek uit afstanden volgt, staat ook de driehoek met de afstanden erbij. Het vinkje blijft aan staan bij volgende opgaven.
- **Zelfde situatie, andere vraag**: dezelfde situatie, maar nu wordt iets anders gevraagd.
- **Situaties kiezen** (uitklapmenu): situaties binnen een niveau aan- of uitzetten.

## Niveaus

| Niveau | Inhoud |
|---|---|
| **1 · basis** | Alleen krachten en hoeken, zonder context of tekst. Twee loodrechte krachten (hoek met sin, cos of tan) en een kracht ontbinden in een assenstelsel. |
| **2 · toegepast** | Lamp aan twee touwen, twee sleepboten (parallellogrammethode), blokje opzij getrokken, blok op een helling, slee trekken, koorddanser, zweefmolen (F<sub>mpz</sub>), geladen balletjes (F<sub>el</sub>). |
| **3 · uitdagend** | Lamp aan ongelijke touwen (twee evenwichtsvergelijkingen), verkeerslicht aan een kabel, krat met een touw de helling op trekken (twee keer ontbinden), reclamebord aan een muur met stang en schuine kabel. Bij de laatste drie bereken je eerst de hoek uit afstanden en daarmee de kracht, of andersom. |

Elke situatie heeft meerdere vraagvarianten (component, hoek of kracht gevraagd) met willekeurige getallen, dus de opgaven zijn eindeloos. Bij niveau 1 en 2 staan alle gegevens in de tekening. Bij niveau 3 staat er ook een lijstje met gegevens, omdat niet alles in de tekening past.

## Variatie in de tekeningen

- Elke opgave komt willekeurig gewoon of links-rechts gespiegeld.
- Waar geen zwaartekracht meespeelt (twee loodrechte krachten, kracht ontbinden, sleepboten) kan de tekening ook boven-onder gespiegeld zijn. Bij kracht ontbinden blijft de x-as naar rechts en de y-as omhoog wijzen; de kracht staat dan in een ander kwadrant.
- Componenten beginnen altijd in het aangrijpingspunt van de kracht.
- Teksten in de tekening blijven altijd leesbaar.
- Heel kleine hoeken (geladen balletjes, koorddanser, verkeerslicht aan een kabel) worden groter getekend, met een melding in de tekening. De getallen kloppen gewoon.
- Alle pijlen zijn doorgetrokken; componenten zijn groen en iets dunner dan de krachten zelf.

## Feedback

- Antwoord goed bij een afwijking van maximaal 2% (hoeken: maximaal 1°).
- Decimalen met komma of punt. Grote of kleine getallen mogen als `3,2·10^5`, `3,2*10^5` of `3,2e5`.
- De app herkent veelgemaakte fouten en legt uit wat er misging, bijvoorbeeld:
  - sin en cos verwisseld, of tan gebruikt waar het niet kan;
  - rekenmachine op RAD in plaats van DEG;
  - massa ingevuld in plaats van zwaartekracht;
  - factor 2 vergeten bij twee touwen of boten;
  - de hoek met de verkeerde lijn uitgerekend (90° − α);
  - vermenigvuldigd in plaats van gedeeld;
  - eenheden niet omgerekend (g → kg, cm → m, nm, boogseconden, lichtjaar).
- Onderaan staat de score: aantal goed, huidige reeks en beste reeks. De score wordt niet opgeslagen.

## Notatie

F<sub>z</sub> (zwaartekracht), F<sub>s</sub> (spankracht), F<sub>n</sub> (normaalkracht), F<sub>w</sub> (wrijvingskracht), F<sub>res</sub>, F<sub>mpz</sub>, F<sub>el</sub>, F<sub>L</sub>. Gebruikt worden g = 9,81 N/kg en de BINAS-waarden voor AE, lichtjaar, elementaire lading en de massa's van proton en elektron.

## Aanpassen

Alles staat in `index.html`. Elke situatie is één functie (`genLamp`, `genHelling`, …) met de vraagvarianten, de uitwerking, de foutpatronen en de tekening. In de lijst `SCEN` staat per situatie de naam en het niveau (`lvl: 1`, `2` of `3`). In `MIRSET` staat per situatie hoe hij gespiegeld mag worden.

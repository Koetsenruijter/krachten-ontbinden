# Hoeken en componenten – oefenen met sin, cos en tan

Een oefenapp voor natuurkunde (bovenbouw havo/vwo). Leerlingen rekenen hoeken en krachtcomponenten uit met sinus, cosinus en tangens. Ze vullen een antwoord in en krijgen direct feedback met de uitwerking, stap voor stap.

De app is één HTML-bestand (`index.html`) zonder installatie of account. Hij werkt in elke moderne browser, ook op een Chromebook of laptop.

## Gebruik

Open de app via GitHub Pages of open `index.html` in de browser.

1. Kies een niveau.
2. Bekijk de tekening: gegeven krachten staan erbij met hun grootte, het gevraagde staat er als "= ?".
3. Vul het antwoord in en klik op **Controleer**.
4. Je ziet of het goed is, de uitwerking en een tip om verder te gaan. In de tekening verschijnen dan de componenten met hun waarden.

Hulp en navigatie:
- **Stappenplan**: algemeen stappenplan plus een tip voor deze opgave, zonder het antwoord te verklappen.
- **Opgave overslaan**: nieuwe opgave, telt niet mee in de score.
- **Zelfde situatie, andere vraag**: dezelfde situatie, maar nu wordt iets anders gevraagd.
- **Situaties kiezen** (uitklapmenu): situaties binnen een niveau aan- of uitzetten.

## Niveaus

| Niveau | Inhoud |
|---|---|
| **1 · basis** | Alleen krachten en hoeken, zonder context. Twee loodrechte krachten (hoek met sin, cos of tan) en een kracht ontbinden in een assenstelsel. |
| **2 · toegepast** | Lamp aan twee touwen, twee sleepboten, blokje opzij getrokken, blok op een helling, slee trekken, koorddanser, zweefmolen (F<sub>mpz</sub>), geladen balletjes (F<sub>el</sub>). |
| **3 · verdieping** | Lamp aan ongelijke touwen, kwikspiegel-telescoop, parallax (kleine hoeken), interferentie (tralie en dubbelspleet), hoeken in het magneetveld. |

Elke situatie heeft meerdere vraagvarianten (component, hoek of kracht gevraagd) met willekeurige getallen, dus de opgaven zijn eindeloos.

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
- Bovenaan staat de score: aantal goed, huidige reeks en beste reeks. De score wordt niet opgeslagen.

## Notatie

F<sub>z</sub> (zwaartekracht), F<sub>s</sub> (spankracht), F<sub>n</sub> (normaalkracht), F<sub>w</sub> (wrijvingskracht), F<sub>res</sub>, F<sub>mpz</sub>, F<sub>el</sub>, F<sub>L</sub>. Gebruikt worden g = 9,81 N/kg en de BINAS-waarden voor AE, lichtjaar, elementaire lading en de massa's van proton en elektron.

## Op GitHub Pages zetten

1. Maak een repository en zet `index.html` (en deze README) erin.
2. Ga naar **Settings → Pages**, kies bij *Source* de branch `main` en de map `/ (root)`, en klik op **Save**.
3. Na een minuut staat de app op `https://<gebruikersnaam>.github.io/<repository>/`.

## Aanpassen

Alles staat in `index.html`. Elke situatie is één functie (`genLamp`, `genHelling`, …) met de vraagvarianten, de uitwerking, de foutpatronen en de tekening. In de lijst `SCEN` onderaan staat per situatie de naam en het niveau (`lvl: 1`, `2` of `3`).

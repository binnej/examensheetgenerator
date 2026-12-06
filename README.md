# Examensheet generator

**Een kant en klare verbetersheet voor Excel, in een paar minuten.**

De Examensheet generator is een eenvoudige webpagina voor leerkrachten secundair onderwijs. Je geeft in de browser de opbouw van je examen in: delen, vragen, maximumpunten, onderdelen en tags. De pagina maakt daar een Excelbestand van waarin je enkel nog de punten van je leerlingen moet intikken. Totalen, percentages per onderdeel en een persoonlijk commentaar per leerling rekent Excel zelf uit.

## Waarom handig?

Een examen verbeteren is meer dan punten optellen. Je wilt ook weten waar de klas het moeilijk mee had en wat je aan elke leerling kunt terugkoppelen. Dat zijn precies de cijfers die dit hulpmiddel voor je klaarzet.

- **Geen formules zelf bouwen.** Je hoeft geen tabellen, sommen of procentberekeningen in te stellen. Alles zit al in het bestand.
- **Vlot punten invoeren.** Je tikt per leerling enkel de behaalde punten per vraag in. Rij 5 bevat de maxima, zodat je meteen ziet wat nog haalbaar is.
- **Inzicht per onderdeel.** Je ziet per leerling en per klas hoe het ging op bijvoorbeeld getallenkennis of meetkunde, niet enkel het eindtotaal.
- **Tags voor een tweede blik.** Met tags (bv. *basis* en *verdieping*) tel je punten samen over onderdelen heen. Zo zie je of een leerling de basisleerstof beheerst, maar verdiepingsvragen mist. Tags tellen niet mee in de eindscore.
- **Persoonlijk commentaar automatisch.** Elke leerling krijgt een zin zoals: *"Jan, op getallenkennis en meetkunde haalde je 80% en 65%. Op de verdieping scoorde je 40%."* Die kun je gebruiken in een rapport of feedbackgesprek.
- **Meerdere delen.** Een examen met bijvoorbeeld een deel zonder en een deel met rekenmachine krijgt per deel een eigen tabel plus een samenvatting.
- **Hergebruik.** Sla je examenopbouw op als JSON-bestand en pas ze volgend jaar of voor een volgend examen aan.
- **Kopieerbaar voor een hele vakgroep.** Eén keer instellen, delen met collega's, klaar.
- **Geen account en geen installatie van software.** Het is één HTML-bestand.

## Hoe gebruik je het?

1. **Algemeen.** Geef de titel van het examen en het aantal leerlingen in. Dat bepaalt hoeveel lege rijen je krijgt.
2. **Onderdelen.** Maak de onderdelen aan waarin je de punten wilt samenvatten, bijvoorbeeld `G` voor getallenkennis en `M` voor meetkunde. Schrijf de beschrijving in kleine letters en zonder leestekens, want ze komt in het commentaar.
3. **Tags (optioneel).** Maak tags aan om vragen over onderdelen heen te groeperen, bijvoorbeeld `B` voor basis en `V` voor verdieping.
4. **Delen.** Voeg de delen van je examen toe. Heeft je examen er maar één, dan blijft het bij Deel 1.
5. **Vragen.** Kies een deel en voeg de vragen toe. Je kunt ze in één keer typen, bijvoorbeeld `5 4 8`, of een voor een aanpassen. Geef elke vraag een onderdeel en, als je wilt, een of meer tags. Ondertussen zie je de totalen per onderdeel.
6. **Excelsheet genereren.** Klik op de knop onderaan. De knop is uitgeschakeld zolang er iets ontbreekt, en de pagina vertelt wat.
7. **Opslaan als JSON.** Wil je de opbouw bewaren of delen? Gebruik *Opslaan als JSON* bovenaan. Met *Laden uit JSON* haal je ze later terug.

### Voorbeeld

| Vraag | Max | Onderdeel | Tag |
|---|---|---|---|
| 1 | 5 | G (getallenkennis) | B (basis) |
| 2 | 4 | G (getallenkennis) | V (verdieping) |
| 3 | 8 | M (meetkunde) | B (basis) |

Het Excelbestand geeft dan per leerling onder meer de punten voor G en M, het totaal op 17, de percentages en een commentaar over de tags *basis* en *verdieping*.

### Het Excelbestand invullen

- Typ in kolom **Naam** de naam van elke leerling vanaf rij 6. De kolom **Voornaam** wordt automatisch ingevuld met het **laatste woord** van de naam. Schrijf dus `Peeters Jan` (familienaam voornaam).
- Vul per vraag de behaalde punten in. Rij 5 (*Maximus Max*) bevat de maxima.
- Totalen, percentages en commentaar verschijnen vanzelf. Het commentaar blijft leeg zolang je geen naam hebt ingevuld.
- Het blad **Instellingen** bewaart de opbouw van je examen als referentie.

## Wat zit er in het Excelbestand?

- Blad **Resultaten** met een tabel *Info lln*, een tabel per deel (vragen, totalen per onderdeel, totaal en %) en een tabel *Samenvatting* (per onderdeel, totaal, tags en commentaar).
- Blad **Instellingen** met onderdelen, tags en vragen.
- Alle berekeningen zijn gewone Excelformules, dus je kunt ze naar eigen wens aanpassen.

## Installeren

Je hoeft niets te installeren. De hele tool is één bestand: `index.html`.

### Optie 1: lokaal gebruiken
1. Download `index.html` (op GitHub: *Code* > *Download ZIP*, of open het bestand en kies *Download raw file*).
2. Dubbelklik erop. Het opent in je browser.

### Optie 2: online zetten via GitHub Pages
1. Maak een GitHub-repository en upload `index.html` en deze `README.md`.
2. Ga naar *Settings* > *Pages*.
3. Kies bij *Source* de branch `main` en de map `/ (root)`, en bewaar.
4. Na enkele minuten staat de pagina online op `https://<jouw-gebruikersnaam>.github.io/<naam-repository>/`.

### Optie 3: op de schoolserver
Zet `index.html` op de website of het intranet van je school. Er is geen server of database nodig.

> Het bestand `Examensheet-generator.html` kun je gewoon hernoemen naar `index.html`.

## Privacy

- Wat je invult blijft in je browser. De generator stuurt geen examens of leerlingengegevens door.
- In het gegenereerde Excelbestand staan geen leerlingnamen. Die typ je er zelf in, lokaal in Excel.
- Je werk wordt automatisch bewaard in de browser waarmee je werkt, zodat je ongestoord kunt verdergaan. Op een gedeelde computer gebruik je *Nieuw leeg examen* om dat te wissen.
- Om te werken laadt de pagina de bibliotheek ExcelJS vanaf cdnjs en lettertypes vanaf Google Fonts. Daarvoor is internet nodig.

## Beperkingen

- Maximaal 1000 leerlingen per bestand.
- De afkortingen van onderdelen en tags moeten uniek zijn.
- De generator werkt met punten per vraag. Halve punten kun je invullen met een komma (`1,5`).
- Voor het openen van het Excelbestand gebruik je Microsoft Excel (of een compatibel programma met ondersteuning voor tabellen).

## Technisch

- Eén HTML-bestand met ingebouwde JavaScript, zonder buildstap.
- Excelbestanden worden in de browser gemaakt met [ExcelJS](https://github.com/exceljs/exceljs) (versie 4.4.0).
- Opslaan en laden van de examenopbouw gebeurt via een eenvoudig JSON-bestand. Oudere JSON-bestanden van de vorige (Python-)versie kun je nog laden, maar zonder tags.

## Feedback

Bruikbaar, onduidelijk of iets wat je mist? Open een *issue* in deze repository.

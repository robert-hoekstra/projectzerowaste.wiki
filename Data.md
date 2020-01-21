Dit gedeelte van de wiki beschrijft de data en wat er mee gedaan wordt.

# Datasets
```javascript
  const dataset = await d3.dsv(";", "dataset/extraBedrijven.csv");
  const sbiCollection = await d3.dsv(";", "dataset/sbi_codes.csv");
  const eventCollection = await d3.dsv(";", "dataset/events_amsterdam.csv");
```
* **dataset** <- een zelfgegenereerde dataset met de volgende kolommen:
Vestigingsnummer, kvk nummer, rechtsvorm, zaaknaam, kvk startdatum, straatnaam, whitespace, suffic, huisnummer, straatnaam_totaal, postcode nummer, postcode letter, Postcode, SBI, ma, di, wo, do, vr, za, zo 

* **sbicollection** <- Een dataset met de betekenis van een sbi code. Deze dataset wordt gebruikt om de codes uit de eerste dataset te verklaren met een beschrijving.

* **eventCollection** <- Een dataset met evenementen en markten gelokaliseerd in Amsterdam. Deze dataset kan optioneel weergeven worden op de kaart om nieuwe correlaties te verklaren.

# Fictieve Data
Voor de dataset **dataset** hebben wij er voor gekozen om een fictieve dataset te genereren welke een echte dataset zou kunnen voorstellen. In dit gedeelte van de wiki leggen wij uit hoe we dat hebben gedaan.

* Vestnummer <- Bestaat uit een reeks van 9 cijfers
* KvkNummer <- Bestaat uit een reeks van 12 cijfers
* Rechtsvorm <- Bestaat uit BV, NV, CV, COF, Maatschap & Eenmanszaak
* Zaaknaam <- Bestaat uit willekeurige namen
* Kvkstart <- Willekeurige data startens vana 01/01/2000
* Strnaam <- Bestaat uit willekeurige namen
* Whitespace <- Nodig om in Numbers een conjunctie te maken met verschillende cellen
* Suffix <- Wordt achter een volledige straatnaam geplakt.
* Huisnr <- Willekeurig getal
* Straatnaam_tot <- Conjunctie van strnaam, whitespace & suffix
* Postcode_nr <- reeks van 4 getallen die voorkomen in de lijst van 79 postcodegebieden in Amsterdam
[Lijst van postcodegebieden](https://postcodebijadres.nl/amsterdam)

* Postcode_le <- reeks van 2 letters/
* Postcode <- conjunctie tussen postcode_nr & postcode_le
* SBI <- Indicator voor hoofdwerkzaamheden van een bedrijf
* Ma <- Willekeurig getal onder de 15
* Di <- Willekeurig getal onder de 15
* Wo <- Willekeurig getal onder de 15
* Do <- Willekeurig getal onder de 15
* Vr <- Willekeurig getal onder de 15
* zat <- Willekeurig getal onder de 15
* zo <- Willekeurig getal onder de 15

## Willekeurige lijsten
De lijsten van nummers zijn gegenereerd door tools te vinden op [random.org](https://www.random.org/)

De lijsten van namen zijn gegenereerd door tools te vinden op [List of random names](http://listofrandomnames.com/index.cfm?generated)



## Importeren van Data
Data wordt door middel van de D3.js library geimporteerd met de `d3.csv` en `d3.dsv(";", dataset)` functies.

De data wordt op die manier geparsed naar een array vol met objecten met key-value pairs. Over deze data kunnen wij itereren, aanpassen, 

## Data uitrekenen
```javascript
  dataset.forEach(element => {
    parseInt(element.ma);
    parseInt(element.di);
    parseInt(element.woe);
    parseInt(element.do);
    parseInt(element.vr);
    parseInt(element.zat);
    parseInt(element.zo);

    const weekTotaal =
      parseInt(element.ma) +
      parseInt(element.di) +
      parseInt(element.woe) +
      parseInt(element.do) +
      parseInt(element.vr) +
      parseInt(element.zat) +
      parseInt(element.zo);


    if (Number.isNaN(weekTotaal)) {
      weekTotaal === 0;
      return weekTotaal;
    }
```

De cijfers per dag worden voor elk element omgezet in een cijfer type.
Vervolgens worden de cijfers bij elkaar opgeteld in de variabele `weekTotaal`. Deze variabele laat per bedrijf zien wat de totalen zijn. Handig om te kijken welk bedrijf de grootste boosdoener is!





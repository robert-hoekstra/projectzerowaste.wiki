Dit gedeelte van de wiki beschrijft de data en wat er mee gedaan wordt.

# Datasets
```
  const dataset = await d3.dsv(";", "dataset/extraBedrijven.csv");
  const sbiCollection = await d3.dsv(";", "dataset/sbi_codes.csv");
  const eventCollection = await d3.dsv(";", "dataset/events_amsterdam.csv");
```
* **dataset** <- een zelfgegenereerde dataset met de volgende kolommen:
Vestigingsnummer, kvk nummer, rechtsvorm, zaaknaam, kvk startdatum, straatnaam, whitespace, suffic, huisnummer, straatnaam_totaal, postcode nummer, postcode letter, Postcode, SBI, ma, di, wo, do, vr, za, zo 

* **sbicollection** <- Een dataset met de betekenis van een sbi code. Deze dataset wordt gebruikt om de codes uit de eerste dataset te verklaren met een beschrijving.

* **eventCollection** <- Een dataset met evenementen en markten gelokaliseerd in Amsterdam. Deze dataset kan optioneel weergeven worden op de kaart om nieuwe correlaties te verklaren. 


## Importeren van Data
Data wordt door middel van de D3.js library geimporteerd met de `d3.csv` en `d3.dsv(";", dataset)` functies.

De data wordt op die manier geparsed naar een array vol met objecten met key-value pairs. Over deze data kunnen wij itereren, aanpassen, 

## Data uitrekenen
```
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





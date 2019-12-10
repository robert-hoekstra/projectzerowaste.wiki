Dit gedeelte van de wiki beschrijft de data en wat er mee gedaan wordt.

# Datasets
* Afval gemeente Amsterdam (CSV)
* Postcodegebieden gemeente Amsterdam (CSV)

## Importeren van Data
Data wordt door middel van de D3.js library geimporteerd met de `d3.csv` en `d3.dsv(";", dataset)` functies.

De data wordt op die manier geparsed naar een array vol met objecten met key-value pairs. Over deze data kunnen wij itereren, aanpassen, 

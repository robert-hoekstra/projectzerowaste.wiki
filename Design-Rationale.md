# In het kort

## Digitale visualisatie: 

* We hebben besloten om zelf een dataset te maken zodat we een breder beeld krijgen van het restafval in heel Amsterdam (zie de data pagina). 
* We hebben gekozen voor de data van de postcodegebieden omdat deze al overeenkwam met de aangeleverde dataset. 
* Het product voldoet aan de wensen van de opdrachtgever omdat: 
* De opdrachtgever kan zien waar, wanneer en door welk bedrijf de meeste afval gegenereerd wordt in Amsterdam (zie de readme voor uitleg van het product) https://github.com/robert-hoekstra/projectzerowaste/wiki/Data. 
* De opdrachtgever ook een andere dataset kan inladen.
* Ontvangen feedback tijdens pitches met de opdrachtgever zijn verwerkt. Dit zijn: 
* Het in acht nemen van het oppervlakte van een postcodegebied. 
* Het uitsluiten van een kaart inclusief water 
* Zorgen voor een helder design


## Fysieke product: 

Het digitale product ondersteunt het digitale eindproduct omdat: 
* De kaart die we gebruiken, dezelfde kaart is als de kaart van het digitale product 
* Het fysieke product in verbinding staat met de digitale dataset (in de ideale wereld).
* De layout hetzelfde is als het digitale product

# Week 1

Wij hebben aan de hand van wat er verteld werd tijdens de eerste pitch, eisen van de opdrachtgever genoteerd. Met behulp van deze eisen zijn wij ideeën gaan genereren. 

Vervolgens hebben wij vragen opgesteld (zie interessante vragen), waarvan we dachten dat ze interessant zijn voor de opdrachtgever. Die vragen willen we kunnen beantwoorden met onze visualisatie. 

Daarna hebben we nagedacht over welke data antwoord geeft op deze vragen en hoe we deze data wilden ordenen. Daaruit volgde het overzichtje.
Ook dachten wij na over de volgorde van de informatie die wordt laten zien kan worden. Daaruit kwam de flow naar voren. 

## Visual
Om een beeld te krijgen over hoe ons product er uit zou gaan zien, deden we inspiratie op door op Pinterest te kijken. We zochten naar dashboards met plattegronden, en pie charts. 
 
Na dit gedaan te hebben konden we beginnen met het schetsen van wireframes. Dit deden wij met behulp van FIGMA, een prototype programma waarmee je samen aan één project kunt werken.

## Tech
De data die wij hebben ontvangen van het lectoraat is een spreadsheet met verschillende gegevens zoals: Vestigingsnummer, KVKnummer, Rechtsvorm, Zaaknaam, KVK-startdatum, Straat, Huisnummer, Postcode, SBI, aantallen per dag maandag tot en met zondag. Er zijn nog meer kolommen beschikbaar maar die hebben wij weggelaten gezien zowel het lectoraat als wij niet konden achterhalen wat de kolommen betekenen.

De data hebben wij vervolgens geanalyseerd samen met andere groepen. Waar wij al gauw tegenaan liepen is dat de data niet voor Amsterdam breed is. Maar alleen voor een kleine regio in de pijp.

We gaan vragen of er meer data beschikbaar is.

## Feedback
Ten slotte ontvingen wij in deze week de eerste feedback bij het gesprek met Frank en Laurens. Een verbeterpunt was om ook na te denken over het fysieke product. Dat hadden we namelijk nog niet gedaan. 


# Week 2

## Visual
Om op ideeën te komen voor het fysieke product hebben wij eerst een Pinterestpagina gemaakt. Vervolgens maakten we een lijstje met ideeën. Tevens stelden wij een testplan op, zodat we deze nog dezelfde week zouden kunnen testen met Corine. Helaas kon zij pas na de vakantie weer afspreken. Een verbeterpunt dat Frank ons gaf bij het feedbackgesprek van deze week, was dat we ook moesten denken aan storytelling en niet alleen droge data moeten laten zien in ons product. 

De data die aangeleverd was bleek inderdaad alleen over De Pijp te gaan. Meer is volgens de opdrachtgever ook niet nodig omdat het idee in principe hetzelfde blijft (als we spreken op basis van schaal).

Gezien de datasets die aangeboden worden door de gemeente van Amsterdam lijkt het ons juist wel interessant om te kijken hoe we data inzichtelijk kunnen maken voor de hele stad.

## Tech
Wij hebben gekozen om een eigen dataset te genereren. Een dataset die voldoet aan het format van het aangeleverde bestand. Deze dataset omvat alle postcodegebieden van Amsterdam. In tegenstelling tot de originele dataset.

Het maken van de dataset is gedaan door te kijken welke rechtsvormen er bestaan, welke postcodegebieden Amsterdam kent, welke SBI codes er bestaan, hoe een kvk en vestigingsnummer eruit ziet.

De dataset is volledig random. Alle waardes zijn random. Er is gekeken naar structuur van de data en of er geen waardes in zitten die niet bestaan of geen betekenis hebben.

Over het genereren van de data is meer te lezen in de wiki op GitHub
De dataset is te vinden op de GitHub repository onder Docs -> Datasets -> ExtraBedrijven.csv

# Week 3

## Visual
Deze week begonnen wij weer met de pitch bij de opdrachtgever en wij presenteerden wederom ons (ondertussen verder uitgewerkte) concept, waarna wij weer nieuwe feedback ontvingen. 
Er waren twee dingen waar we nog naar moesten kijken: 

De kleuren op de kaart waren niet goed van elkaar te onderscheiden. 
De verhouding klopt niet als je een groot gebied vergelijkt met een klein gebied. 

Het eerste punt was logisch omdat het nog een schets was dat we lieten zien, en de kleuren nog niet vast stonden. We waren van plan om als alles gecodeerd zou zijn, in de laatste week nog te gaan stijlen. Een oplossing voor het tweede punt was om de oppervlakte van een gebied mee te nemen in de vergelijking, waardoor de verhouding wel zou kloppen. Dit 

Verder zijn we in deze week flink aan de slag gegaan met het fysieke prototype. Eerst zijn we langs het Makerslab gegaan om te vragen hoe alles daar in zijn werk gaat. De aantekeningen die wij maakten kwamen goed van pas bij het ontwerpen (schetsen etc.) van het product.  

Ons idee was om een panel te maken met daarop een 3d model van de kaart van Amsterdam, en daaronder lampjes die de postcodegebieden zouden belichten. Hoe helderder het lampje, hoe meer bedrijfsafval er op dat gebied gegenereerd zou worden. Voor die lampjes wilden wij een Arduino gaan gebruiken en deze via knoppen (per dag een knop) aan te gaan sturen. Als er op een knop van maandag wordt gedrukt, verschijnt de data van maandag. Omdat deze koppeling lastig te realiseren is in de beperkte tijd die we hebben voor het project, kan de de data in dit geval gefaked worden door de lampjes alvast van te voren af te stellen. 

We besloten om niet de postcodegebieden te gebruiken maar de stadsdelen. Zo zouden we meer ruimte hebben voor de lampjes. Een probleem dat we tegenkwamen tijdens het ontwerpen van het 3D model van de kaart was, dat ThinkerCad (het programma dat we gebruikten naar aanraden van een medewerker in het Makerslab) een aantal lijnen niet kon lezen. Dat kwam omdat de lijnen te scherp waren en daarom hebben we alle (8) onafhankelijke stadsdelen opnieuw overgetrokken en deze ingeladen.  Dit werkte, en ThinkerCad kon de lijnen lezen. Echter waren de lijnen te dun voor een stabiele constructie. Als we de lijnen dikker hadden gemaakt, zouden de lampjes van de Arduino niet meer passen. De gehele kaart groter maken was ook geen optie omdat het maximale formaat van de 3D printer 20x20 cm is. 

Uiteindelijk hebben we de kaart uit laten snijden door de laser printer. Dat resulteerde tot ons eerste prototype. De feedback die wij hierover ontvingen door Frank was: 
De gaten voor de arduino knoppen waren wat aan de grote kant in vergelijking met de kaart. 
Er was weinig margin aan de zijkant van de kaart. 

## Tech
De dataset is goedgekeurd door het lectoraat en de argumentatie om een grotere dataset te maken is goedgekeurd.

We zijn aan de slag gegaan om de kaart van Amsterdam te projecteren met D3. De postcodegebieden inclusief oppervlakte per m2 worden aangeleverd in GeoJson format.

Met D3 worden deze ingeladen en geprojecteerd. Om vervolgens te kunnen interacteren met de eindgebruiker. De gebruiken gebruikt de kaart om meer te weten te komen over een bepaald gebied. Dat kan op basis van een weektotaal of van een dagdeel. De tooltip laat extra informatie zien op basis van een eventuele selectie.

# Week 4

## Visual
Deze week legden wij op maandag de focus weer even op het digitale product. In week 2 hadden wij namelijk een testplan en een prototype gemaakt, en die konden we nu gaan testen met Corine. De testresultaten komen erg overeen met de eerdere ontvangen feedback uit week 3. Toch was het handig om even te testen met opdrachtgever zelf om te zien wat haar indruk van het product was. Nieuwe inzichten die naar voren kwamen: 

We gebruiken nu een kaart met postcodegebieden inclusief water. Op het water zitten natuurlijk geen bedrijven en als je twee gebieden met elkaar gaat vergelijken en daarbij het oppervlakte meeneemt, zou het water eigenlijk weggelaten moeten worden.
De schakelknop die de gebieden laat zien waar de meeste afval wordt gegenereerd, was lastig te vinden. Het zou handig zijn als er een label bij de knop staat. 

Na de test zijn we direct op zoek gegaan naar een kaart met postcodegebieden in Amsterdam exclusief water. Die vonden wij op de site van de gemeente bij de open maps data. Voor het fysieke product besloten wij toch ook deze kaart te gaan gebruiken en de kaart met de stadsdelen niet meer te gebruiken. Deze keuze is gebaseerd op het feit dat ons digitale product de postcodegebieden laat zien in Amsterdam en het zou raar zijn als het fysieke product daar niet bij aansluit doordat het stadsdelen laat zien. Het fysieke product is namelijk een toevoeging aan het digitale product. Door deze iteratieslag zijn we ook van het Arduino idee afgestapt. We hebben een nieuw ontwerp voor het fysieke product bedacht. 
Bij het Makerslab zijn we weer langs gegaan voor tips en advies over het materiaal. Ook hebben we gevraagd hoe het maken van een doosje werkt. Daar is een aparte site voor. De kaart svg hebben we in het programma op het doosje geplakt. 

## Tech
De data wordt steeds informatiever door meer variabelen toe te kennen. We kregen de opmerking dat het handig zou zijn als je een bepaalde ratio in een postcodegebied kan uitlezen. Zodat je weet of het totaal aantal afval dat er in een postcodegebied wel een beetje in verhouding staat tot de andere gebieden. We kijken dan naar aantal zakken vuil, aantal bedrijven en oppervlakte van het postcodegebied.

Naast de ratio valt er nu uit te lezen wie de grootste vervuiler is. Hoeveel afval de nummer één produceert. Het zou in principe ook mogelijk moeten zijn om meer informatie te winnen over wat voor soort afval er wordt geproduceerd.

Je kunt ook zien wat het totaal is voor een geselecteerd postcodegebied. En welke andere bedrijven er in dat gebied bij de top 10 horen.

# Week 5

Deze week zijn we bezig geweest met de afronding van het product. Voor het fysieke product zijn we nog een keer naar het Makerslab gegaan. De berekende data 
Het fysieke product is in elkaar gezet en het digitale product is vormgegeven. Verder hebben we de opleveringen 
Deze week stond in het teken van het omschakelen naar GitHub Wiki en het documenteren van het proces voor ieder individu. De applicatie staat live en de laatste tweaks worden nog toegevoegd betreft de opmaak en de leesbaarheid. Readme is aangevuld. 


# Taakverdeling 

## Tech
Robert heeft als techer de taak op zich genomen om het digitale product te realiseren. 
Verder heeft hij: Telkens voor een mooie powerpointpresentatie gezorgd bij de pitches, het proces van het tech-gedeelte omschreven in de design rationale, de productomschrijvingen geschreven, en de documentatie op github verzorgd.  

## Visual
Stella en Oemar hebben zich de eerste twee weken vooral beziggehouden met de visualisatie van het digitale product. Oemar begon met het maken van wireframes en Stella stelde eerst wat interessante vragen op, waar de visualisatie antwoord op zou moeten gaan geven. Vaak werd er samen overlegd (ook met Robert) en werkten Oemar en Stella gelijktijdig zelfstandig in Figma, waarin ze wireframes ontwierpen. Verder in de laatste drie weken lag de focus op het fysieke product. Om te kijken of de opdrachtgever tevreden was met de wireframes is er in week 3 gezamenlijk een test uitgevoerd met de opdrachtgever. Taken zoals advies vragen over de beste materialen, informatie vragen in het Makerslab etc. werden vaak door één persoon gedaan. Het bouwen van het product in het Makerslab werd samen gedaan. In de laatste week heeft Oemar uiteindelijk gezorgd voor de afwerking van het product (de onderdelen samenstellen tot het eindproduct) en Stella heeft zich beziggehouden met het schrijven van de Design Rationale. Oemar zocht voor het digitale product nog naar iconen die goed bij elkaar passen. Verder is er met zijn drieën in de laatste week weer nagedacht over de vormgeving van het digitale product.  


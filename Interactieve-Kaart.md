#Interactieve Kaart
Het voornaamste deel van de applicatie is natuurlijk de postcode kaart. In dit deel van de wiki wordt uitgelegd hoe de kaart tot stand is gebracht.

## Concept
De kaart laat alle postcode gebieden van Amsterdam zien. Als de gebruiker op een dag klikt wordt er een nieuwe kaart getekend met verschillende dichtheden van kleur gebaseerd op de hoeveelheid afval dat te vinden is in dat gebied op de geselecteerde dag.

Het klikken op een gebied laat meer informatie zien over dat gebied door de data van het grootste bedrijf te laden. Daarbij worden 9 extra bedrijven geladen in een bar chart die zo samen de top 10 van dat postcode gebied beschrijven.

## Techniek
De techniek achter de applicatie bestaat voornamelijk uit: HTML5, CSS3, JavaScript.
De library wordt online opgehaald. Voor offline toepassingen raden wij aan om met een NPM installeren D3 lokaal te installeren en toe te voegen aan het head element van de `index.html` file.

### D3
D3 is een JavaScript library waarmee rauwe data omgezet kan worden in datavisuals. D3 werkt door de visuals in SVG elementen te tekenen en deze in de DOM te plaatsen.

#### D3 Code 

De visual wordt afgevuurd met de functie `renderChart(parameter)`
Daaraan kunnen er 3 parameters worden meegegeven die worden meegenomen in de 
```javascript
function renderChart(data1, data2, data3) {
var width = 760;
var height = 600;
var div = d3.select("body")
		    .append("div")   
    		.attr("class", "tooltip")               
        .style("opacity", .9)

var svg =  d3.select("#chart")
.append("svg")
.attr("width", width)
.attr("height", height)

var projection = d3.geoMercator();
var path = d3.geoPath().projection(projection);
d3.json("dataset/geojson2.json", function(err, geojson) { 
      projection.fitSize([width,height],geojson); // adjust the projection to the features
      // svg.append("path").attr("d", path(geojson)); // draw the 
      
      // features section
      console.log(geojson.features)

      svg.selectAll("path")
      .data(geojson.features)
      .enter()
      .append("path")
      .attr("d", path)
      .style("stroke", "#fff")
      .style("stroke-width", "1")
      .style("fill", "red")
      .on("mouseover", function(geojson) {      
        div.transition()        
             .duration(200)      
             .style("opacity", .9);      
             div
             .text(geojson.properties.Postcode4)
             .style("left", (d3.event.pageX) + "px")     
             .style("top", (d3.event.pageY - 28) + "px")
             console.log(geojson.properties.Postcode4)

             d3.selectAll("path")
             .attr("d", path)
             .style("fill-opacity", "0.5")

             d3.select(this)
             .attr("d", path)
             .style("fill", "red")
             .style("fill-opacity", "1")

             

             
        
             
    })
    .on("click", function(geojson) {
      let selectedPostalcode = geojson.properties.Postcode4
      let selectedSurface = geojson.properties.Opp_m2

      // function postcodecheck(parameter){
      //   if (parameter === dataset.POSTCODE_NR){
      //     console.log(dataset.POSTCODE_NR)
      //   }
      // }

      // postcodecheck(this)


      d3.selectAll("path")
      .classed("selectedPostalcode", false)
      .attr("d", path)
      .style("fill-opacity", "0.1")
      .style("fill", "rgb(91	121	153	)");


      d3.select(this)
      .classed("selectedPostalcode", true)
      .attr("d", path)
      .style("fill", "red")
      .style("fill-opacity", "1");

      d3.select("#selectedArea")
      .text("Je hebt postcode " + selectedPostalcode + " geselecteerd")
      d3.select("#postalcode")
      .text("Postcodegebied: " + selectedPostalcode)
      d3.select("#surface")
      .text(selectedSurface + " m2")

      console.log(
        geojson.properties.postcode4
      )



    })
  
      // fade out tooltip on mouse out               
      .on("mouseout", function(geojson) {       
          div.transition()        
             .duration(500)      
             .style("opacity", 1);


          d3.selectAll("path")
          .attr("d", path)
          .style("fill", "rgb(91	121	153	)")
          .style("fill-opacity", "1")

      })
})}

```

### Client-Side
Alle handelingen worden client-side berekend. Dus de druk op de bandbreedte is klein en de applicatie werkt op het grote deel van alle apparaten die uitgerust zijn met een Chromium Browser.
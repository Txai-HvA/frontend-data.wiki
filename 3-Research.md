# SVG

**S**calable **V**ector **G**raphics, is een op XML gebaseerd bestandsformaat voor statische en dynamische vectorafbeeldingen. Het is een open standaard van het W3C (Wikipedia, 2021).

## rect attributes

- width = breedte
- height = hoogte
- x = x-as coördinaat 
- y = y-as coördinaat 
- rx = horizontale hoekradius van de rect

(MDN, 2021)


## circle attributes

- cx = x-as coördinaat van het middelpunt van de cirkel
- cy = y-as coördinaat van het middelpunt van de cirkel
- r = radius

(MDN, 2021)

## path attributes

- d = defineert de vorm van de path

(MDN, 2021)

## mask

Het mask-attribuut is een presentatie-attribuut dat voornamelijk wordt gebruikt om een bepaald <mask>-element te binden aan het element waartoe het attribuut behoort. 

(MDN, 2021)

## Algemene attributes

- fill = vul kleur
- fill-opacity = vul kleur doorzichtigheid
- stroke = omlijning kleur
- stroke-width = omlijning breedte
- stroke-opacity = omlijning doorzichtigheid

(MDN, 2021)

# d3

## join()

Een data-join creëert een overeenkomst tussen een array van data en een selectie van HTML- of SVG-elementen (DOM elementen) (D3 in Depth, 2021).

Een array joinen met HTML/SVG-elementen betekent dat: 
- HTML- (of SVG-)elementen worden toegevoegd of verwijderd zodat elk array-element een bijbehorend HTML- (of SVG-)element heeft 
- Elk HTML/SVG-element kan worden gepositioneerd, vergroot/verkleint en gestyled volgens de waarde van het bijbehorende array-element 

**Voorbeeld**

```javascript
d3.select(container)
  .selectAll(element-type)
  .data(array)
  .join(element-type);
```

- container is een CSS-selectorstring die een enkel element specificeert dat de samengevoegde HTML/SVG-elementen zal bevatten 
- element-type is een string die het type element beschrijft waaraan het deelneemt (bijv. 'div' of 'circle') 
- array is de name van de array die joined wordt

- .select definieert het element dat de functie zal hebben van een container (of parent) voor de samengevoegde HTML/SVG-elementen 
- .selectAll definieert het type element dat aan elk array-element wordt toegevoegd (bijv selectAll("text") selecteerd alle text elementen)
- .data definieert de array die wordt samengevoegd 
- .join voert de join uit. Hier worden HTML- of SVG-elementen toegevoegd en verwijderd 


## enter(), update() & exit()

De enter-functie moet een element toevoegen aan elk element van de enter-selectie. De enter-selectie bestaat uit 'placeholder'-elementen die de elementen vertegenwoordigen die moeten worden toegevoegd (D3 in Depth, 2021).

De update-functie is optioneel en stelt je in staat om bestaande DOM elementen te updaten (D3 in Depth, 2021).

De exit-functie is ook optioneel en verwerkt DOM elementen die moeten worden verwijderd (D3 in Depth, 2021). 

**In mijn code**

```javascript
  // DATA JOIN
  const rect = g.selectAll('rect').data(new_data).join(
    // ENTER 
    // new DOM elements
    (enter) => {
      const rect_enter = enter.append('rect').attr('x', 0);
      return rect_enter;
    },
    // UPDATE
    // update existing DOM elements
    (update) => update,
    // EXIT
    // removes DOM elements that aren't associated with data
    (exit) => exit.remove()
  );
```

## .scaleLinear()

De .scaleLinear() methode wordt gebruikt om een visueel scale punt te maken. Deze methode wordt gebruikt om data values om te zetten in visuele variabelen (GeeksforGeeks, 2020). 

```javascript
const xscale = d3.scaleLinear().range([0, width]);
```

## .scaleBand()

De .scaleBand() methode wordt gebruikt om een nieuwe bandschaal te construeren met het domain gespecificeerd als een array van waardes en de range als de minimale en maximale omvang van de banden. Deze functie splitst het bereik op in n banden waarbij n het aantal waarden in de domain array is (GeeksforGeeks, 2019). 

**Voorbeeld**

```javascript
d3.scaleBand().domain(array of values).range(array of values);
```

**In mijn code**

```javascript
const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.2);
```

## .domain()

domain is de complete set van waardes (Stack Overflow, 2017). In het voorbeeld hieronder zijn dat 33 & 64. 

```javascript
let scale = d3.scale.linear().domain([33, 64]).range([0, 600]);
```

In mijn code hieronder zijn dat 0 & 20.

```javascript
  let quantizeScaleBars = d3.scaleQuantize()
    .domain([0, 20])
      .range(["#a5ffef", "#cdf564", "#cb1582", "#191414", "#ffffff"]);
```

## .scaleQuantize()

.scaleQuantize accepteert continue input en output een aantal discrete hoeveelheden die worden gedefinieerd door de range (D3 in Depth, 2021). In het geval van mijn code hieronder is de range "#a5ffef", "#cdf564", "#cb1582", "#191414" & "#ffffff". In het domain gaat van 0 t/m 20. Er zijn 20 bars en 5 kleuren. Dat houdt in dat elke 4 bars een andere kleur krijgen.

```javascript
  let quantizeScaleBars = d3.scaleQuantize()
    .domain([0, 20])
      .range(["#a5ffef", "#cdf564", "#cb1582", "#191414", "#ffffff"]);
```

## .scaleOrdinal()

De .scaleOrdinal() methode wordt gebruikt om de ordinale schaal met de gegeven range en domain te maken en terug te geven. Als de domain en de range niet zijn gegeven, worden beide ingesteld op lege array. Dit soort schalen hebben een discreet domain en range (GeeksforGeeks, 2020). 

**In mijn code**

```javascript
  let ordinalScalePie = d3.scaleOrdinal()
    .domain(new_data)
      .range(["#cdf564", "#4100f5", "#cb1582", "#191414", "#ffffff"]);
```

## .arc()

De .arch() methode creëert een cirkel waar .innerRadius() het gat in het midden aangeeft en .outerRadius() de radius aangeeft (Edupala, 2020).

**In mijn code**

```javascript
  let arcGenerator = d3.arc().innerRadius(90).outerRadius(radius);
```

## arc.centroid()

De arc.centroid() methode wordt gebruikt om het middelpunt van de middellijn van de arc te berekenen. Het middelpunt dat wordt gegenereerd, wordt berekend met (startAngle+endAngle)/2 en (innerRadius+outerRadius)/2 (GeeksforGeeks, 2020).

**In mijn code**

```javascript
  //Slices Text
  userSongPieChartSVG
    .selectAll("slices")
    .data(data_ready)
    .enter()
      .append("text")
      .text((d) => d.value)
      .attr("transform", (d) => `translate( ${arcGenerator.centroid(d)})`)
      .attr("fill", (d) => ordinalScaleText(d.value));
```


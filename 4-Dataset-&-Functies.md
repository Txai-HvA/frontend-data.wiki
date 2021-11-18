# Barchart

## sortFromHighToLow()

Sorteert liedjes van hoog naar laag aantal plays.

```javascript
function sortFromHighToLow(data) {
  data = data.sort(function(a, b) { return b.playCount - a.playCount });
  return data;
}
```

## sortFromLowToHigh()

Sorteert liedjes van laag naar hoog aantal plays.

```javascript
function sortFromLowToHigh(data) {
  data = data.sort(function(a, b) { return a.playCount - b.playCount });
  return data;
}
```

## filterTop()

Veranderd het aantal rijen van de gegeven array.

```javascript
function filterTop(data, amount) {
  data = data.slice(0, amount); 
  return data;
}
```

## createRect()

Creëert de bars van het aantal plays per liedje in de barchart met bijbehorende animaties.

```javascript
function createRect(g, new_data, rectX) {
  //DATA JOIN
  const rect = g.selectAll("rect").data(new_data).join(
    //ENTER 
    //new DOM elements
    (enter) => {
      const rect_enter = enter.append("rect").attr("x", 0);
      return rect_enter;
    },
    //UPDATE
    //update existing DOM elements
    (update) => update,
    //EXIT
    //removes DOM elements that aren't associated with data
    (exit) => exit.remove()
  );

  //quantizeScaleBars. In this case, 20 colors divided by the range of colors(5)
  let quantizeScaleBars = d3.scaleQuantize()
    .domain([0, 20])
      .range(["#a5ffef", "#cdf564", "#cb1582", "#191414", "#ffffff"]);

  rect
    .attr("class", "bar")
    .attr("x", rectX)
    .attr("rx", 2)//rounded corners
    .attr("height", yscale.bandwidth())//bar thickness
    .transition()
      .ease(d3.easeElastic)//Animation when the amount of shown songs gets changed
      .attr("y", (d, i) => yscale(`${d.artistName} - ${d.songName} - #${i+1}`))
    .style("fill", function(d, i) {
      return quantizeScaleBars(i);
    })
    .transition()//Animation when the bars appear
      .ease(d3.easeBack)
      .delay(function(d, i) {
        return i * 40;
      })
      .attr("width", (d) => xscale(d.playCount) / 2);//width of the bars

  //Links to the LastFM page of the song
  rect.on("click", (i, d) => window.open(d.url));
}
```

## createImages()

Creëert de images van de liedjes in de barchart.

```javascript
function createImages(g, new_data) {
  //DATA JOIN
  const images = g.selectAll("image").data(new_data).join(
    //ENTER 
    //new DOM elements
    (enter) => {
      const image_enter = enter.append("svg:image").attr("x", 0);
      return image_enter;
    },
    //UPDATE
    //update existing DOM elements
    (update) => update,
    //EXIT
    //removes DOM elements that aren't associated with data
    (exit) => exit.remove()
  );

  //Ads images in front of the bars
  images.attr("xlink:href", (d) => d.image["#text"])//gets image url
      .attr("x", -38)
      .attr("y", (d, i) => yscale(`${d.artistName} - ${d.songName} - #${i+1}`))
      .attr("width", yscale.bandwidth())
      .attr("height", yscale.bandwidth());

  //Links to the LastFM page of the song
  images.on("click", (i, d) => window.open(d.url));
}
```

Helaas blijkt het dat LastFM hun API heeft gewijzigd waardoor er geen cover afbeeldingen kunnen worden opgehaald en alles vervangen wordt door een ster:

> We’ve made changes to our API in order to limit abuse and improve the service for everyone, in line with our API Terms of Use. While we allow API users to have access to a lot of data through the API, it has always been against our API Terms of Use for third parties to use audio, audiovisual, images or artwork. In some instances, some data may have been indirectly accessible through a small number of API calls, and so as part of the recent API clean-up, we have corrected that anomaly. If your application is affected, please refer to our API Terms of Use to ensure your compliance.

## createLabels()

Creëert de labels voor de playcount van de liedjes in de barchart.

```javascript
function createLabels(userSongPieChartSVG, new_data, labelY, labelX) {
    //DATA JOIN
    const labels = userSongPieChartSVG.selectAll(".playCountLabel").data(new_data).join(
      //ENTER 
      //new DOM elements
      (enter) => {
        const label_enter = enter.append("svg:text").attr("x", 0);
        return label_enter;
      },
      //UPDATE
      //update existing DOM elements
      (update) => update,
      //EXIT
      //removes DOM elements that aren't associated with data
      (exit) => exit.remove()
    );

  //quantizeScaleText, where text has different colors depending on playCount
  let quantizeScaleText = d3.scaleQuantize()
  .domain([0, 20])
    .range(["#cb1582", "#4100f5", "#a5ffef", "#ffffff", "#191414"]);

  labels.attr("class","playCountLabel")
          .style("fill", function(d, i) {
            return quantizeScaleText(i);
          })
          .attr("x", (d) => xscale(d.playCount) / 2 + labelX)
          .attr("y", (d, i) => yscale(`${d.artistName} - ${d.songName} - #${i+1}`)  + labelY)
          .attr("dy", ".75em")
          .transition().delay((d, i) =>  i * 50)//Animation where the labels fade in one by one
            .style("opacity", 1)
            .text((d) => d.playCount);
}
```

## filterAmountOfSongs

Veranderd de hoeveelheid liedjes die weergeven worden.

```javascript
d3.select(filterAmountOfSongs).on("input", function() {
  const newSize = d3.select(this).property("value");  
    
  if(newSize => 5 && newSize <= 20) {
      const filtered_data = dataSongs.slice(0, newSize);//Cuts off the rows that are below newSize 
      updateBarChart(filtered_data); //Update the chart with all the filtered data
  } else {
      updateBarChart(dataSongs); //Update the chart with all the data
  }
});
```

## filterSort

Sorteert de barchart van hoog naar laag aantal plays of laag naar hoog aantal plays.

```javascript
d3.select(filterSort).on("change", function() {
  const selectedOption = d3.select(this).property("value");  
  if(selectedOption == "HighLowPlayCount") {
    dataSongs = sortFromHighToLow(dataSongs);
  } else if(selectedOption == "LowHighPlayCount") {
    dataSongs = sortFromLowToHigh(dataSongs);
  }
  updateBarChart(dataSongs);
});

```

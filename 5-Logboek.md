# Dag 1 (8 november)

Vandaag heb ik gekeken wat er allemaal mogelijk is met SVG (rect, circle, path, attributen) en ik heb hiervan de kennis toegepast op [de svg afbeelding uit deze repo](https://github.com/Razpudding/svg-experiment).

https://media2.giphy.com/media/8O0S478Zz4yYtmTQbJ/giphy.gif

Verder heb ik schetsen gemaakt van de grafieken die ik wil maken met d3. De grafiek veranderd als je deze dingen aanpast:
- Het aantal rijen 
- Gebruikersnaam 
- Genre 
- Periode


![Eerste schets](https://i.imgur.com/vimVraW.png)
![Tweede schets](https://i.imgur.com/qt409yk.png)

# Dag 2 (9 november)

Vandaag heb ik [D3-Node](https://www.npmjs.com/package/d3-node) package geinstalleerd. Bij de semi-live coding sessie werd npm afgeraden, dus ben ik het maar niet gaan gebruiken. 

Ik heb naar een tutorials gekeken over d3. De [eerste](https://www.youtube.com/watch?v=BDpBAFvdjYo) was goed te volgen, maar die maakte niet gebruik van geen enter(), update() en exit(). Vervolgens ben ik gaan kijken naar de [tutorial](https://www.sgratzl.com/d3tutorial/) van Samuel Gratzl. Ik ben dit gaan aanpassen zodat dit gaat werken met mijn data en ik ben begonnen met het maken van filters. Op dit moment werken de filters niet tegelijk. Ook heb ik geprobeerd een plaatje toe te voegen per bar, maar dat is nog niet gelukt. Waarschijnlijk ga ik morgen kijken hoe ik het laat werken met de LastFM data.

# Dag 3 (10 november)

Ik heb mijn project van functional programming een beetje aangepast. Ik heb de opdracht van week 1 er uit gehaald en het gedeelte met de LastFM API
zo aangepast dat het een json bestand terug geeft. Deze gebruik ik in mijn grafiek. Ik heb daarbij ook plaatjes en url's opgehaald.
Door middel van quantizeScale heb ik de bars verschillende kleuren gegeven (per 10 bars). Ook staat de artiesten naam nu voor de track naam.

![Bar chart](https://i.gyazo.com/44f5e4731065129bfa7832373cdcbac3.png)

Wat ik nog voor elkaar wil krijgen:
- playCount in de bar
- cover foto van het liedje of artiest tussen de naam en bar
- animatie waarbij de de bars 1 voor 1 in sliden van beneden naar boven

# Dag 4 (11 november)

Vandaag heb ik wat animaties toegevoegd aan de barchart. Ook is het gelukt om [afbeeldingen](http://bl.ocks.org/hwangmoretime/c2c7128c5226f9199f87) naast de bars te krijgen. Helaas blijkt het dat LastFM hun API heeft gewijzigd waardoor 
er geen cover afbeeldingen kunnen worden opgehaald:

> We’ve made changes to our API in order to limit abuse and improve the service for everyone, in line with our API Terms of Use.
While we allow API users to have access to a lot of data through the API, it has always been against our API Terms of Use for third parties to use audio, audiovisual, images or artwork. In some instances, some data may have been indirectly accessible through a small number of API calls, and so as part of the recent API clean-up, we have corrected that anomaly. If your application is affected, please refer to our API Terms of Use to ensure your compliance.

Namen worden meer naar links verplaatst naast de afbeeldingen. De x axis lijn is nu verborgen, omdat ik het aantal plays in de bars wil hebben. Ook is de y axis lijn verborgen. 

[Barchart](https://i.gyazo.com/2c5a410f731ddcf471794c55d6e798d9.mp4)

# Dag 5 (12 november)

Vandaag heb ik de playCount labels op de bars gekregen door te kijken naar 3 verschillende bronnen ([1](http://jsfiddle.net/enigmarm/3HL4a/13/), [2](https://stackoverflow.com/questions/42491106/add-labels-to-bar-chart-d3), [3](http://bl.ocks.org/chule/8097388))

Verder heb ik er voor gezorgt dat de labels [infaden](https://stackoverflow.com/questions/43300959/d3-ease-fade-image-in). Ik ben van een top 50 favorite songs naar top 20 gegaan, omdat het te veel tekst is.

Wat ik nog wil doen:
- Als het aantal nummers veranderd wordt, moeten de afbeeldingen en labels meescalen

# Dag 6 (15 november)

Als het aantal nummers veranderd wordt, worden de afbeeldingen en labels nu mee gescaled. Top favorite songs heeft nu een minimum van 5 en een maximum van 20. Verder heb ik de styling aangepast. x-positie van de labels moet nog mee scalen.

# Dag 7 (16 november)

Vandaag heb ik mijn wiki geupdate aan de hand van de gekregen [feedback](https://github.com/Txai-HvA/frontend-data/wiki/6-Peer-Review). Verder heb ik meer comments toegevoegd en mijn code meer in aparte functies opgesplitst. Ook heb ik de positionering van de labels gefixed.

d3.select(filterAmountOfSongs).on("change", function()) verwijderd, want d3.select(filterAmountOfSongs).on("input", function()) was al genoeg.

# Dag 8 (17 november)

Als je nu op een bar of image klinkt, wordt er gelinkt naar het bijbehorende liedje ([1](https://stackoverflow.com/questions/32305898/link-in-d3-bar-chart), [2](https://stackoverflow.com/questions/7077770/window-location-href-and-window-open-methods-in-javascript)).

Verder kan je nu de sorting van de barchart veranderen:
- High-Low playcount
- Low-High playcount

Ik ben nu bezig een [pie](https://www.d3-graph-gallery.com/graph/pie_annotation.html) chart er in te zetten voor de favoriete artiesten van een user.

# Dag 9 (18 november)

Vandaag heb ik de styling aangepast, door mijn code heen gekeken en geoptimaliseerd. Verder heb ik de wiki en README geupdate. Ook heb ik gewerkt aan de pie chart.


# Dag 10 (19 november)

.
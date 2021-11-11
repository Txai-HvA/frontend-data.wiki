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

Ik heb naar een tutorials gekeken over d3. De [eerste](https://www.youtube.com/watch?v=BDpBAFvdjYo) was goed te volgen, maar die maakte niet gebruik van geen enter(), update() en exit(). Vervolgens ben ik gaan kijken naar de [tutorial](https://www.sgratzl.com/d3tutorial/) van Samuel Gratzl. Ik ben dit gaan aanpassen zodat dit gaat werken met mijn data en ik ben begonnen met het maken van filters. Op dit moment werken de filters niet tegelijk. Ook heb geprobeerd een plaatje toe te voegen per bar, maar dat is nog niet gelukt. Waarschijnlijk ga ik morgen kijken hoe ik het laat werken met de LastFM data.

# Dag 3 (10 november)

Ik heb mijn project van functional programming een beetje aangepast. Ik heb de opdracht van week 1 er uit gehaald en het gedeelte met de LastFM API
zo aangepast dat het een json bestand terug geeft. Deze gebruik ik in mijn grafiek. Ik heb daarbij ook plaatjes en url's opgehaald.
Door middel van quantizeScale heb ik de bars verschillende kleuren gegeven (per 10 bars). Ook staat de artiesten naam nu voor de track naam.

![Bar chart](https://i.gyazo.com/44f5e4731065129bfa7832373cdcbac3.png)

Wat ik nog voor elkaar wil krijgen:
- playCount in de bar
- cover foto van het liedje of artiest tussen de naam en bar
- animatie waarbij de de bars 1 voor 1 in sliden van beneden naar boven

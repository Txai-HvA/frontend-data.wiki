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

# enter(), update() & exit()

## enter()

De enter-functie moet een element toevoegen aan elk element van de enter-selectie. De enter-selectie bestaat uit 'placeholder'-elementen die de elementen vertegenwoordigen die moeten worden toegevoegd (D3 in Depth, 2021).

![enter()](https://i.gyazo.com/fa58cce86b2f387c564eaf73a562f025.png)

## update()

De update-functie is optioneel en stelt je in staat om bestaande DOM elementen te updaten (D3 in Depth, 2021).

![update()](https://i.gyazo.com/6309dbf7a4e64e93b170817010c426ac.png)

## exit()

De exit-functie is ook optioneel en verwerkt DOM elementen die moeten worden verwijderd (D3 in Depth, 2021). 

![exit()](https://i.gyazo.com/eb8242f8ad0e7dee54771fb54e9ee272.png)
## Woensdag 17-11

Vandaag ga ik mij eerst focussen op het verwerken van feedback die ik gister heb ontvangen. De feedback die ik heb ontvangen is om nog wat meer te proberen met transities en om code comments over mijn gehele code toe te voegen. Nu heb ik hier en daar wel wat comments geplaatst, maar nog niet in het hele document. Ik besluit hier eerst mee te beginnen, aangezien dit niet veel tijd in beslag neemt. Vervolgens richt ik mij op de transitie. Ik had gister al een transitie toegevoegd voor mijn bars, maar nu wil ik er ook één toevoegen voor mijn X en Y as. Ik hoef geen gekke transitie, maar besluit de assen in te laten faden door ze een _opacity_ van 0 te geven en met de transitie dit om te zetten naar 1.

```js
g_xAxis = g.append('g')
    .style('opacity', 0);

g_yAxis = g.append('g')
    .style('opacity', 0);

g_xAxis
    .transition()
    .duration(700)
    .style('opacity', 1);

g_yAxis
    .transition()
    .duration(700)
    .style('opacity', 1);
```

Hierna richt ik mij op de styling van mijn visualisatie. Hiervoor geef ik een subtiele achtergrondkleur en vervolgens geef ik de bars een kleur in dezelfde tint, maar dan donkerder. Hiervoor houd ik de _opacity_ van de bars iets onder 1, zodat bij hover van de bars de _opacity_ terug gezet kan worden naar 1. Verder stijl ik ook de tooltip nog wat bij en zorg ik dat de uitlijning van al mijn tekst elementen gelijk loopt met mijn visualisatie om het wat netter te laten staan. Tot slot pas ik het font nog aan, aangezien het nu een _serif_ font is en ik persoonlijk de _sans-serif_ fonts wat mooier vind. In de afbeelding hieronder is het eindresultaat hiervan te zien.

![Eindproduct](https://github.com/dannyfrelink/frontendData/blob/main/images/eindproduct.png)

## Donderdag 18-11

Aangezien ik de afgelopen dagen vrijwel alleen maar bezig ben geweest met mijn code, heb ik nog geen tijd gehad om mijn GitHub er fatsoenlijk uit te laten zien. Het enige wat ik goed heb bijgehouden is om elke dag een stukje in mijn logboek te schrijven. Vandaag ga ik hier dus verder mee aan de gang. Ik begin met het schrijven van een README voor mijn repository en dat verloopt vrij soepel. 

Vervolgens richt ik mij op mijn Wiki. Ik voeg een custom sidebar toe, zodat de navigatie in mijn Wiki een stuk makkelijker wordt. In deze sidebar link ik naar alle verschillende pagina's die ik al eerder heb geschreven. Ook schrijf ik een welkomstpagina, zodat je niet op een lege pagina terecht komt bij het inladen van mijn Wiki. Tot slot zorg ik ervoor dat ik al mijn bronnen APA heb geschreven voor mijn bronnenlijst.
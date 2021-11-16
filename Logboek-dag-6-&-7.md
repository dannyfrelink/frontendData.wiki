## Maandag 15-11

Ik begin de dag met verder werken aan het opsplitsen van mijn JS bestand in aparte bestanden. Ik heb hiervoor vorige week al een map gemaakt en hier mijn functies in opgesplitst. Hier krijg ik nog een hoop errors bij die ik stapsgewijs ga proberen op te lossen. Als eerste ga ik aan de slag met het hosten van een _HTTP-Server_, zodat ik gebruik kan maken van _import_ in JS. Hiervoor krijg ik een foutmelding in mijn terminal dat ik geen toestemming heb om de NPM package te downloaden (`Error: EACCES: permission denied, access '/usr/local/lib/node_modules'`). Ik ging op zoek naar een oplossing en die vond ik door deze lijn in mijn terminal te schrijven:

```
sudo chown -R ownerName: /usr/local/lib/node_modules
```

Hierna kon ik de package downloaden en mijn eigen server hosten. Zoals ik al aangaf, is het een error na error wegwerken en verschijnt er dus meteen weer een nieuwe. Dit keer is het een error waarvan ik geen idee heb wat het betekent, namelijk `net::ERR_ABORTED 404 (Not Found)`. Het ziet ernaar uit dat het niet lukt om een bepaalde pagina te vinden, maar ik snap niet waarom. Ik doorzoek verschillende artikelen en ze zeggen telkens allemaal hetzelfde. Iedereen raadt aan om met de NPM package _express_ te gaan werken en ik besluit het te proberen. Helaas werkt dit niet en houd ik dezelfde error als hiervoor. Ik besluit YouTube te raadplegen en ik vind een video die het perfect uitlegt. Het was zo simpel als ervoor zorgen dat je _.js_ toe te voegen aan je _import_. En inderdaad, dit was de oplossing voor deze error.

```js
import { init } from './init.js';
```

De enige errors waar ik nu nog mee overblijf is dat sommige variabelen nog niet bekend zijn in sommige JS bestanden. Deze foutmeldingen doorloop ik allemaal door telkens een simpele _import_ toe te voegen in deze JS bestanden om de variabelen op te kunnen halen. En ineens zie ik mijn grafiek weer in mijn browser verschijnen en doet ie het weer zoals voorheen. Er staat in mijn console nog wel een foutmelding over dat ie een waarde niet kan lezen, maar in de browser is te zien dat ie deze waarde wel degelijk leest.

## Dinsdag 16-11

Ik ga vandaag verder werken aan de kleine dingetjes. Ik begin met het opschonen van mijn code door kleine onnodige stukjes weg te halen en functies op dezelfde manier te schrijven. Ook verander ik wat kleine dingetjes in de styling om mijn gehele document er iets mooier uit te laten zien. Vervolgens ging ik verder met een moeilijkere taak, namelijk het proberen weg te filteren van kleine bars. Doordat de valuta's flink uit elkaar lopen, zijn sommige bars zo klein dat ik vind dat ze weinig toevoegen aan de grafiek (zie afbeelding).

![Grote en kleine bars](https://github.com/dannyfrelink/frontendData/blob/main/images/groot-verschil-rects.png)

Ik heb geprobeerd om te kijken wanneer de waarde van mijn `<rect>` groter is dan 1 en deze dan alleen te laten zien (zie hieronder).

```js
const filteredRect = rectEnter._groups.map(rect => {
    return rect.map(r => {
        if (r.width.baseVal.value > 1) {
            return r
        }
    })
});
```

Helaas lukt het niet om op deze manier de waarde vinden, aangezien het aangeeft dat de value van de baseVal voor alle rects 0 is, terwijl er eerst gewoon de waarde getoond wordt. Ik besluit dus om op zoek te gaan naar een andere manier om mijn probleem op te lossen. Ik besluit om het punt aan te pakken waarbij de width attribute aan mijn `<rect>` wordt gegeven. Hier ga ik hetzelfde te werk door te kijken wanneer de value groter is dan 1, wil ik hem terug laten komen. Wanneer ik in de _if_ statement `console.log(xScale(d.value))` neerzet, krijg ik de resultaten die ik wil, maar als ik deze terug wil laten komen, blijft mijn grafiek hetzelfde als ervoor.

```js
rect.transition()
    .attr('height', yScale.bandwidth())
    .attr('width', (d) => {
        if (+xScale(d.value) > +1) {
            return xScale(d.value)
        }
    })
    .attr('y', (d) => yScale(d.currency));
```

Ik kies ervoor om te accepteren dat ik het niet voor mekaar krijg en mij te richten op een ander onderdeel. Ik wil de mouseover states toe gaan voegen aan mijn grafiek. Hiervoor ga ik Suwi zijn tutorial als richtlijn gebruiken. Ik maak een nieuwe functie aan, waarin ik de _tooltip_ aanmaak. Daarna maak ik drie functies aan voor de _mouseover_, _mousemove_ en _mouseleave_ state. Aangezien ik niet letterlijk de code van Suwi hiervoor kan gebruiken, pas ik een aantal dingen aan, zodat ik mijn functies werkend krijg. Tot slot roep ik de functies allemaal aan door _.on_ aan mijn rect toe te voegen.

#### Aparte module
```js
function createTooltip() {
    var tooltip = d3
        .select("#scatter-line")
        .append("div")
        .style("opacity", 0)
        .attr("class", "tooltip");

    return tooltip;
}
```

#### Tooltip toepassen
```js
import { createTooltip } from './tooltip.js';
const tooltip = createTooltip();

const mouseover = function () {
    tooltip.style('opacity', 1);
};
const mousemove = function (d) {
    tooltip
        .html(`Exact value: ${d.target.__data__.value}`)
        .style('left', d3.pointer(event, this)[0] + 55 + 'px')
        .style('top', d3.pointer(event, this)[1] + 55 + 'px');
};
const mouseleave = function () {
    tooltip.style("opacity", 0);
};

// Join the data with rectangle elements
const rect = g.selectAll('rect')
    .data(continent, (d) => d.currency)
    .join(
        // Create rectangle elements
        (enter) => {
            const rectEnter = enter.append('rect')
                .attr('x', 0);
            rectEnter.append('title');
            return rectEnter;
        },
        // Update existing elements
        (update) => update,
        // Remove elements (not associated with data)
        (exit) => exit.remove()
    )
    .on('mouseover', mouseover)
    .on('mousemove', mousemove)
    .on('mouseleave', mouseleave);
```

Tot slot ben ik vandaag nog even gaan kijken naar het toevoegen van een transition op mijn bar chart. Hiervoor merk ik dat de transitie telkens van linksboven naar rechtsonder beweegt, terwijl ik er juist voor wil zorgen dat het van links naar rechts beweegt. Ik begin wat te puzzelen en al snel besef ik me dat ik de transitie op de vorming van zowel de X als de Y attribute van mijn rect toevoeg. Ik pas dit aan naar alleen die op de X as en kies een leuke transition uit en mijn transition is compleet.

```js
rect
    .attr('height', yScale.bandwidth())
    .attr('y', (d) => yScale(d.currency))
    .transition()
    .attr('width', (d) => xScale(d.value))
    .duration(2000)
    .ease(d3.easeBackOut.overshoot(1.7));
```
## Maandag 08-11

Vandaag beginnen we de dag rustig. Het programma bestaat voor het grootste gedeelte uit onderzoek doen naar SVG's en daarnaast ook wat experimenteren met deze elementen. Aangezien ik hierover een aparte Wiki pagina heb geschreven en het weinig zin heeft om dat hier te herhalen, kunt u het beste [mijn onderzoek](https://github.com/dannyfrelink/frontendData/wiki/SVG) bekijken. Hierin staat ook alle informatie over hoe ik heb geëxperimenteerd met SVG's.

## Dinsdag 09-11

Na het onderzoek van gister, is het vandaag tijd om aan de slag te gaan met D3. Ik ben helaas ziek en heb dus de uitleg over D3 gemist. Het is dus aan mij de taak om dit zelf allemaal uit te gaan vogelen. Ik begin met de linkjes die zijn gedeeld vanuit de les en merk al gauw dat ik het taaie stof vind om doorheen te komen. Ik besluit om de voorbeelden van gemaakte code voor een bar chart te bekijken en deze zelf proberen toe te passen op mijn code. Ik kopieer mijn oude code van Functional programming en probeer D3 hier aan toe te voegen. Dit werkt echter niet en ik ga van error naar error.

Eerst loop ik vast op het feit dat mijn oude werk gebruik maakt van een _fetch()_ en het voorbeeld vanuit de les de data ophaalt met _d3.json_. Wanneer ik simpelweg de link uit de _fetch()_ kopieer naar de _d3.json_ werkt het data ophalen niet zoals ik wil. Als ik wil kijken wat er allemaal in de _console.log_ gebeurt, loop ik tegen meerdere errors aan. Ik maak gebruik van _import_ om een NPM Package op te halen, maar wanneer je hier gebruik van maakt, krijg je een foutmelding in de browser. Ik probeer _require_, maar ook dit geeft een error met de browser.

Om mijn problemen in de browser op te lossen, ben ik 5 uur lang bezig geweest. Ik heb van alles geprobeerd, maar niks leek te werken. Google geeft verschillende opties weer die allemaal niet doen wat ik probeer te bereiken. Ik heb eigen servers geprobeerd te hosten, [Browserify](https://browserify.org/) gebruikt, etc om dit op te lossen, maar ik liep telkens weer vast bij een nieuwe error. Uiteindelijk besluit ik het na 5 uur op te geven en gelukkig voel ik me wel al iets beter, waardoor ik morgen op school om hulp kan vragen.

## Woensdag 10-11

Na een lange tijd ziek te zijn geweest en dus niet op school aanwezig te zijn geweest, is vandaag eindelijk weer het moment dat ik naar school kan. Dat komt ook goed uit, aangezien ik, zoals je bij de vorige dag kan lezen, compleet vastloop. Bij het eerste moment die ik heb, besluit ik dan ook om direct om hulp te vragen. Suwi helpt mij met mijn problemen en al gauw weet ik hoe ik aan de slag kan. Hij vertelt mij dat ik gewoon _fetch()_ kan blijven gebruiken om mijn data in te laden en dat ik voor mijn NPM package eens zou kunnen kijken naar de CDN versie hiervan. Ik ga opzoek naar de juiste package en ik vind al snel degene die ik gebruik in een CSV file. Voor het inladen van deze file gebruik ik onderstaande code, waarmee ik de data van de file aan een function meegeef.

```js
d3.csv('https://cdn.jsdelivr.net/npm/countries-list@2.6.1/dist/countries.csv')
    .then(getCountriesData)
```

Vervolgens ben ik verder gegaan met het schrijven van mijn code in deze functie. Ik had de code die niet te maken had met mijn data al geschreven en deze kon ik dus gewoon hergebruiken. Dit gaat om het aanmaken van de margins, de DOM elementen, de scales en de X en Y axis. Hieronder is mijn code hiervoor terug te vinden.

```js
// Toevoeging D3
const margin = { top: 40, right: 20, bottom: 20, left: 120 };
const height = 750 - margin.top - margin.bottom;
const width = 1000 - margin.left - margin.right;

// Creating SVG element with attributes
const svg = d3.select('body').append('svg')
    .attr('height', height + margin.top + margin.bottom)
    .attr('width', width + margin.left + margin.right)

// Creating Group element with attributes
const g = svg.append('g')
    .attr('transform', `translate(${margin.left}, ${margin.top})`)

const xScale = d3.scaleLinear()
    .domain(europe.map(d => d.value))
    .range([0, width])

const yScale = d3.scaleBand()
    .domain(europe.map(d => d.currency))
    .rangeRound([0, height])
    .paddingInner(0.1)

const xAxis = d3.axisTop()
    .scale(xScale)
const g_xAxis = g.append('g')
    .attr('class','x axis');

const yAxis = d3.axisLeft()
    .scale(yScale)
const g_yAxis = g.append('g')
    .attr('class','y axis');
```

Hierna ging ik verder met het schrijven van een update functie waarbij ik voor het gemak één van mijn continenten aanhield als mijn dataset. Ik heb hiervoor gebruik gemaakt van het voorbeeld die wij hebben gekregen op Codepen en geprobeerd om deze toe te passen op mijn code. Dit ging vrij gemakkelijk en al snel kreeg ik het voor elkaar om de data van één continent weer te geven in een bar chart met deze code.

```js
function update() {
    // Update the scales
    xScale.domain([0, d3.max(europe, (d) => d.value)]);
    yScale.domain(europe.map((d) => d.currency));
    // Render the axis
    g_xAxis.transition().call(xAxis);
    g_yAxis.transition().call(yAxis);


    // Render the chart with new data

    // DATA JOIN use the key argument for ensurign that the same DOM element is bound to the same data-item
    const rect = g.selectAll('rect').data(europe, (d) => d.currency).join(
        // ENTER 
        // new elements
        (enter) => {
        const rectEnter = enter.append('rect').attr('x', 0);
        rectEnter.append('title');
        return rectEnter;
        },
        // UPDATE
        // update existing elements
        (update) => update,
        // EXIT
        // elements that aren't associated with data
        (exit) => exit.remove()
    );

    // ENTER + UPDATE
    // both old and new elements
    rect.transition()
        .attr('height', yScale.bandwidth())
        .attr('width', (d) => xScale(d.value))
        .attr('y', (d) => yScale(d.currency));

    rect.select('title').text((d) => d.currency);
}

update()
```

Als vervolg ben ik aan de slag gegaan met ervoor zorgen dat ik met bovenstaande functie ervoor kan zorgen dat ik meerdere continenten in kan laden. Hiervoor heb ik wederom het voorbeeld van Codepen gebruikt voor de filterfunctie en ben ik deze gaan aanpassen, zodat het aansluit op mijn dataset. Ik heb radio buttons aangemaakt en deze een value meegegeven van het continent waar het bij hoort. Vervolgens ben ik in mijn filterfunctie gaan kijken naar wanneer de buttons aangevinkt zijn, aan welke value deze dan gelijk is en op basis daarvan een waarde meegegeven aan mijn update functie.

#### HTML
```html
<form>
    <label><input type="radio" name="filter" value="EU" id="filter" checked />Europe</label>
    <label><input type="radio" name="filter" value="NA" id="filter" />North America</label>
    <label><input type="radio" name="filter" value="SA" id="filter" />South America</label>
    <label><input type="radio" name="filter" value="AF" id="filter" />Africa</label>
    <label><input type="radio" name="filter" value="AS" id="filter" />Asia</label>
    <label><input type="radio" name="filter" value="OC" id="filter" />Oceania</label>
</form>
```

#### JS
```js
function update(continent) {
    //update the scales
    xScale.domain([0, d3.max(continent, (d) => d.value)]);
    yScale.domain(continent.map((d) => d.currency));
    //render the axis
    g_xAxis.transition().call(xAxis);
    g_yAxis.transition().call(yAxis);


    // Render the chart with new data

    // DATA JOIN use the key argument for ensurign that the same DOM element is bound to the same data-item
    const rect = g.selectAll('rect').data(continent, (d) => d.currency).join(
        // ENTER 
        // new elements
        (enter) => {
        const rectEnter = enter.append('rect').attr('x', 0);
        rectEnter.append('title');
        return rectEnter;
        },
        // UPDATE
        // update existing elements
        (update) => update,
        // EXIT
        // elements that aren't associated with data
        (exit) => exit.remove()
    );

    // ENTER + UPDATE
    // both old and new elements
    rect.transition()
        .attr('height', yScale.bandwidth())
        .attr('width', (d) => xScale(d.value))
        .attr('y', (d) => yScale(d.currency));

    rect.select('title').text((d) => d.currency);
}

update(europe)

d3.selectAll('#filter').on('change', function() {
    // This will be triggered when the user selects or unselects the checkbox
    const checked = d3.select(this).property('checked');
    if (checked === true) {
        // Checkbox was just checked
        // Keep only data element whose country is US
        if(d3.select(this).node().value === 'EU') {
            const filteredData = europe;
            update(filteredData);
        }
        if(d3.select(this).node().value === 'NA') {
            const filteredData = northAmerica;
            update(filteredData);
        }
        if(d3.select(this).node().value === 'SA') {
            const filteredData = southAmerica;
            update(filteredData);
        }
        if(d3.select(this).node().value === 'AF') {
            const filteredData = africa;
            update(filteredData);
        }
        if(d3.select(this).node().value === 'AS') {
            const filteredData = asia;
            update(filteredData);
        }
        if(d3.select(this).node().value === 'OC') {
            const filteredData = oceania;
            update(filteredData);
        }
    }
})
```
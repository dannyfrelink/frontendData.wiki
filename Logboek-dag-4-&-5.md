## Donderdag 11-11

Aangezien ik de afgelopen dagen veel vastliep en dus weinig tijd over had om aan mijn Wiki te werken, was deze vrij verwaarloosd. Ik kies er dus voor om deze ochtend te gaan gebruiken om deze bij te werken. Voor het logboek was het lastig om wat dingen neer te zetten en vooral code blokken toe te voegen, aangezien ik vrij veel vast liep en dus niet echt werkende code overhield.

Nadat mijn Wiki up to date was, ging ik verder met mijn code. Ook hiervoor koos ik ervoor om vandaag te gebruiken om mijn code op te schonen in plaats van deze uit te breiden. Ik had code geschreven die zeker werkend was, maar alles behalve clean. De reden dat ik niet meteen cleane code heb geschreven, is simpelweg omdat ik deze manieren niet aan de praat kreeg. Vandaar dat ik ook hulp moet inschakelen om dit voor mekaar te krijgen. En deze hulp (Suwi genaamd) heeft mij zeker enorm geholpen. Hij vraagt of ik een backup heb van mijn code (wat ik op GitHub heb) en gooit mijn hele code om. Hij verdeelt alle onderdelen in verschillende functions en roept deze functies telkens aan in een nieuwe _then()_ in mijn _fetch(). Met _return_ geeft hij telkens een waarde mee, zodat ik die in de volgende _then_ weer tot mijn beschikking heb. Ik vind het erg interessant om te zien hoe hij te werk gaat en leer hier ook erg veel van. Hieronder is te zien waar hij mijn code in heeft veranderd.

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
    .attr('transform', `translate(${margin.left}, ${margin.top})`);

d3.csv('https://cdn.jsdelivr.net/npm/countries-list@2.6.1/dist/countries.csv')
    .then(getCurrency)


function getCurrency(countries) {
    fetch('https://exchangerate-api.p.rapidapi.com/rapid/latest/EUR', {
        'method': 'GET',
        'headers': {
            'x-rapidapi-host': 'exchangerate-api.p.rapidapi.com',
            'x-rapidapi-key': 'd049923f05mshe1a2ad3cc776bebp102006jsnd2a7bbcc040d'
        }
    })
        .then(res => res.json())
        .then(data => cleanUpData(data, countries))
        .then(init)
        .then(addContinentChangeListener)
}


// Sorteer API per continent
const filterContinents = (data, continent) => {
    return Object.keys(data.rates).map(key => {
        if (continent.has(key) && key !== 'EUR') {
            return { currency: key, value: data.rates[key] };
        }
    });
}



function updateChart(continent, scales) {
    const { xScale, yScale, g_xAxis, g_yAxis, xAxis, yAxis } = scales;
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


function init(countryMap) {
    const europe = countryMap['EU'];
    const scales = defineScales(europe);
    updateChart(europe, scales);
    return countryMap;
}


function defineScales(continent) {
    const scales = {
        xScale: d3.scaleLinear()
            .domain(continent.map(d => d.value))
            .range([0, width]),

        yScale: d3.scaleBand()
            .domain(continent.map(d => d.currency))
            .rangeRound([0, height])
            .paddingInner(0.1),
    };

    const axis = {
        xAxis: d3.axisTop()
            .scale(scales.xScale),
        g_xAxis: g.append('g')
            .attr('class', 'x axis'),

        yAxis: d3.axisLeft()
            .scale(scales.yScale),
        g_yAxis: g.append('g')
            .attr('class', 'y axis')
    }
    return {
        ...scales,
        ...axis
    }
}

function cleanUpData(data, countries) {
    const sortCurrencies = continent => {
        return countries
            .filter(country => country.Continent === continent)
            .map(country => country.Currency.split(',').shift())
            .reduce((j, k) => j.add(k), new Set())
    }

    const europeanCurrencies = sortCurrencies('Europe');
    const southAmericanCurrencies = sortCurrencies('South America');
    const northAmericanCurrencies = sortCurrencies('North America');
    const africanCurrencies = sortCurrencies('Africa');
    const asianCurrencies = sortCurrencies('Asia');
    const oceanianCurrencies = sortCurrencies('Oceania');
    return {
        'EU': filterContinents(data, europeanCurrencies).filter(d => !!d),
        'SA': filterContinents(data, southAmericanCurrencies).filter(d => !!d),
        'NA': filterContinents(data, northAmericanCurrencies).filter(d => !!d),
        'AF': filterContinents(data, africanCurrencies).filter(d => !!d),
        'AS': filterContinents(data, asianCurrencies).filter(d => !!d),
        'OC': filterContinents(data, oceanianCurrencies).filter(d => !!d)
    }
}

function addContinentChangeListener(countryMap) {
    d3.selectAll('#filter').on('change', function () {
        debugger;
        // This will be triggered when the user selects or unselects the checkbox
        const checked = d3.select(this).property('checked');
        if (checked === true) {
            // Checkbox was just checked
            // Keep only data element whose country is US
            const dropdownValue = d3.select(this).node().value;
            const continent = countryMap[dropdownValue]
            const scales = defineScales(continent);
            updateChart(countryMap[dropdownValue], scales)
        }
    })
}
```

Het enige probleem nu nog is dat er telkens bij het klikken op een filter een nieuwe grafiek tevoorschijn komt, maar de oude niet verdwijnt. Dit ga ik proberen zelf op te lossen, maar als het niet lukt, kan ik morgen weer om hulp vragen. Ook ga ik mijn functies verdelen in aparte JS bestanden, zodat ik niet één lang JS bestand heb met al mijn code hierin.
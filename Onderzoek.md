## SVG:

SVG's schrijf je met behulp van XML (Extensible Markup Language). Je begint de SVG door simpelweg een element toe te voegen aan je HTML genaamd `<svg></svg>`. Dit element geef je een _version_ en een _xmlns_ attribute mee. Vervolgens kan je binnen dit element aangeven wat voor vormen je wilt creëren. Zo heb je het element `<rect />` die een rechthoekige vorm teruggeeft. Deze vorm kan je zowel een _height_ als een _width_ meegeven die de grootte van de vorm bepaalt. Mocht je de vorm ronde hoeken willen geven kan je deze met _rx_ en _ry_ een waarde meegeven hoe rond je ze wilt maken. Er bestaat ook een `<circle />` element die zoals je zou verwachten een cirkel weergeeft. Voor dit element kan je met _cx_ en _cy_ bepalen waar je het figuur wilt weergeven. De grootte van de cirkel kan je bepalen door de radius (_r_) mee te geven aan het element.

```html
<svg version="1.1" xmlns="http://www.w3.org/2000/svg">
    <rect height="200" width="100" rx="4" ry="4" />
    <circle cx="175" cy="75" r="75" />
</svg>
```

Om bovenstaande elementen te stijlen, kan je gewoon simpele CSS toevoegen. Om de kleur van het element aan te passen kan je gebruik maken van _fill_. Ook kan je een border meegeven aan je element door _stroke_ te gebruiken en de dikte van deze border kan je bepalen met _stroke-width_. Hieronder is een voorbeeld te zien van de styling van bovenstaande elementen.

```css
svg rect {
    fill: blue;
    stroke: red;
    stroke-width: 3px;
}

svg circle {
    fill: green;
}
```

Het is ook mogelijk om een eigen vorm te creëren met code door gebruik te maken van het `<path />` element. Met die element kan je lijnen trekken en deze lijnen stijlen in jouw CSS. Waar de lijnen precies getrokken moeten worden, kan je bepalen binnen het _d_ (draw) attribute. Hierbinnen kan je het virtuele punt van contact ergens naar toe verplaatsen zonder of met een lijn te zetten door commands toe te voegen. Dit doe je door gebruik te maken van _M_ (zonder lijn) of _L_ (met lijn) te schrijven gevolgd door de plek waar je het heen wilt verplaatsen. Het eerste getal wat je hierbij meegeeft is de locatie op de X as en het tweede getal de locatie op de Y as. Hieronder is een voorbeeld te zien waarin ik een achthoek heb gebruikt met behulp van `<path />`.

#### HTML
```html
<path d="M150,150 L200,200 L200,250 L150,300 L100,300 L50,250 L50,200 L100,150 L150,150" />
```

#### CSS
```css
svg path {
    fill: yellow;
    stroke: black;
    stroke-width: 4px;
}
```

Het `<path />` element kent naast de _M_ en _L_ command ook een _A_ (arche of boog). Hiermee kan je zoals de benaming al aangeeft een lijn maken die een boog aanhoudt. De _A_ command krijgt vier waardes met zich mee die allemaal invloed hebben op de boog. De eerste waarde geeft aan wat de verhoudingen zijn van de boog. Dit doe je wederom door zowel een X als een Y waarde mee te geven. De tweede waarde omschrijft de X-as rotation en heeft vrijwel altijd een waarde van 0. De derde waarde bestaat wederom uit twee waardes. De eerste waarde is de _large arche flag_ en de tweede waarde de _sweep flag_. Deze kunnen allebei een waarde hebben van of 0 of 1 en bepalen samen wat voor soort boog het wordt en welke kant de boog op beweegt. De laatste waarde aan deze command geeft aan waar je wilt dat de boog eindigt door wederom een X en Y waarde te geven. Hieronder is mijn voorbeeld terug te zien waarmee ik de vorm van Packman heb nagemaakt.

```html
<path d="M400,400 L450,425 L400,450 A70,70 0 1,0 400,400" />
```

Er bestaat ook nog een _Q_ command voor `<path />`. Deze command werkt vrij gemakkelijk en geeft een gebogen lijn weer waarbij het begin van de lijn lijkt te worden getrokken door een magneet. Er kunnen twee waardes mee worden gegeven aan deze command. De eerste waarde geeft de locatie weer waarvan je de lijn als een magneet naar zich toe wilt laten trekken. De tweede waarde geeft simpelweg de eindlocatie van de lijn weer. Beide waardes krijgen wederom zowel een X als een Y waarde mee voor de locatie. Er bestaat nog een command die vrijwel hetzelfde doet, namelijk de _C_ command. Deze krijgt alleen drie waardes mee, waarbij de eerste twee waardes de trekpunten van de magneet weergeven en de derde waarde is wederom het eindpunt. De laatste command is de _Z_ command. Deze zorgt er simpelweg voor dat er een lijn getrokken wordt vanaf het punt waar de lijn nu is naar het beginpunt van het figuur.

Ik besloot ook nog wat dingen uit te proberen om beter te leren werken met SVG's. Ik besloot eerst te kijken of het mij zou lukken om een animatie toe te voegen aan 1 van de SVG's. Eerst deed ik dit door een _:hover_ state in CSS toe te voegen. Dit werkte in principe prima, alleen doordat ik het begin van de `<path />` eerst met de command _M_ een ander beginpunt had gegeven, draait niet alleen de vorm om zijn as, maar draait de hele vorm in zijn geheel een rondje. Ik heb het ook geprobeerd door het element `<animateTransform />` toe te voegen en ook dit werkt hetzelfde als met de CSS manier, alleen dit keer is het niet pas bij de _:hover_ state. Ook heb ik nog een ovaal toegevoegd met een gradient als kleur.

#### HTML manier animatie
```html
<path d="M150,150 L200,200 L200,250 L150,300 L100,300 L50,250 L50,200 L100,150 L150,150">
    <animateTransform attributeType="xml" attributeName="transform" type="rotate" from="360 8.4 9.5" to="0 8.4 9.5" dur="0.5s" additive="sum" repeatCount="indefinite" />
</path>
```

#### CSS manier animatie
```css
svg path:hover {
    animation-name: turnAround;
    animation-duration: 5s;
}

@keyframes turnAround {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(360deg);
    }
}
```

#### Gradient ovaal
```html
<linearGradient id="grad1" x1="0%" y1="0%" x2="100%" y2="0%">
    <stop offset="0%" stop-color="rgb(255,255,0)" stop-opacity="1" />
    <stop offset="100%" stop-color="rgb(255,0,0)" stop-opacity="1" />
</linearGradient>
<ellipse cx="200" cy="70" rx="85" ry="55" fill=url(#grad1) />
```

Met de visualisatie in gedachte ben ik tot slot nog even gaan kijken of het mij zou lukken om een grafiek vorm te maken. Hiervoor heb ik een `<path />` gebruikt en hier met de _L_ command telkens de lijn verplaats om zo uiteindelijk een grafiek met lijntjes, op zowel de X als de Y as, over te houden.

```html
<path d="M50,50 L45,50 L50,50 L50,75 L45,75 L50,75 L50,100 L45,100 L50,100 L50,125 L45,125 L50,125 L50,150 L45,150 L50,150 L50,175 L45,175 L50,175 L50,200 L75,200 L75,205 L75,200 L100,200 L100,205 L100,200 L125,200 L125,205 L125,200 L150,200 L150,205 L150,200 L175,200 L175,205 L175,200 L200,200 L200,205" />
```
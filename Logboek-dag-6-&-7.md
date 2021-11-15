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


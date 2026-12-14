# mailblue.md aanmaken

Deze route maakt het werkbestand `mailblue.md` aan, één keer, aan het begin. Het doel: de huidige stand van het account doornemen en vastleggen. Je leest het account uit en verandert er niets aan. Het enige dat je schrijft is het bestand zelf.

**De vragenronde is verplicht.** Je schrijft het bestand nooit voordat alle onderwerpen uit stap 3 met de eigenaar langs zijn geweest. Ook niet als de omschrijvingen in het account compleet lijken, als je bijna alles kunt afleiden, als het account groot is, of als de eigenaar vraagt het bestand te leveren of te downloaden. Wat je kunt afleiden, leg je voor als voorstel ter bevestiging; het vervangt de vraag niet. Een bestand met `[INVULLEN]` op plekken die je had kunnen vragen, is fout.

**Nakijken, niet gokken.** Wie of wat een tag zet, of een tag iets start, wat een automation doet en welke lijsten en tags hij zet of weghaalt, haal je uit de starttriggers en stappen die je echt hebt uitgelezen. Nooit uit de naam van een tag of automation, ook niet als een automation precies zo heet als de tag. Een voorstel bevat alleen wat je hebt nagekeken. Kon je iets niet nakijken, zeg dat in het voorstel met wat je wel zag, en vraag het.

Het account is de bron. Je vraagt niet naar een inrichtingsdocument, opschoonplan of ander document, en je zoekt er zelf ook niet naar: niet in Drive, niet in Notion, niet in mappen. Noemt of uploadt de eigenaar zelf een document, dan lees je dat en gaat wat daarin besloten is voor wat je uit het account afleidt.

## 1. Opening

Houd de opening kort en in gewone taal: dat je het account doorneemt en vastlegt hoe het nu staat, dat je niets verandert, en op welk account je werkt (alleen de accountnaam). Geen koppelingsdetails en geen aantallen in dit bericht. Na het uitlezen zet je altijd eerst de onderwerpen van je vragen kort genummerd onder elkaar (één regel per onderwerp, alleen de onderwerpen die voor dit account gelden), en begin je met onderwerp 1. Dit overzicht sla je nooit over.

Account en koppeling zoek je zelf uit:
- Haal de account-URL op via de koppeling, zoals in `koppelingen.md`. Zie je precies één account, dan is dat het. Vraag de accountnaam alleen als je hem niet kunt zien of als je er meer dan één ziet.
- Kijk welke koppelingen werken (ActiveCampaign-koppeling, Composio of allebei); dat vraag je niet.
- Zie je in Composio meer dan één ActiveCampaign-verbinding, kies dan de verbinding die op hetzelfde account zit (controleer met één leescall op de lijsten). Kun je dat niet vaststellen, vraag dan welke van haar is. Welke verbinding het is, en dat het niet de standaardverbinding is, zet je in het bestand onder Composio-verbinding, niet in de chat.
- Klopt het account niet met wat de eigenaar zei: stop.

Staat er op een plek uit Stap 1 van de skill al een `mailblue.md`, lees die dan eerst en neem over wat nog klopt met het account (betekenis van tags, definities, sjablonen, afspraken, het logboek, de lijst Opruimen). Staan er in het logboek dingen die de eigenaar nog zelf zou verwijderen, kijk dan per item op ID na of het nog bestaat; wat nog bestaat gaat naar onderwerp Opruimen, wat weg is niet. Zoek daarvoor alleen op de bestandsnaam `mailblue.md`, niet naar andere documenten.

## 2. Uitlezen, alleen lezen

Haal op:
- lijsten: naam, ID, aantal actief ingeschreven contacten, lijstbeschrijving, herinneringstekst, website;
- tags: naam, ID, omschrijving, aantal contacten;
- automations: naam, ID, starttrigger, aan of uit, en hun stappen uitgelezen: of ze mail sturen, welke tags ze zetten en weghalen, welke lijsten ze inschrijven en uitschrijven. Lees de stappen van elke automation uit die je in een voorstel noemt; de naam zegt niet wat hij doet;
- mappen (labels) met ID;
- segmenten die ze zelf gemaakt heeft, met ID en voorwaarde;
- de laatste campagnes per voorvoegsel, om de naamregel, de basis, de lijst en de uitsluitingen per soort te zien;
- sjablonen: automations en campagnes die als basis voor iets nieuws dienen (meestal uit, met SJABLOON of TEMPLATE in de naam of in een eigen map), en de opgeslagen mailsjablonen;
- campagnes en automations met `[VERWIJDEREN]` vooraan in de naam: die wachten op opruimen.

Laat weg: lijsten en tags waarvan de omschrijving begint met `Gestopt op` of `ARCHIEF`, en de automatische segmenten `Segment van ...`. Sjablonen laat je niet weg, ook al staan ze uit.

## 3. Voorstellen en vragen, één voor één

Je stelt eerst je vragen, wacht op de antwoorden, en schrijft daarna pas het bestand. Eén vraag tegelijk, en wacht na elke vraag op het antwoord. Waar je een antwoord uit het account kunt halen (een omschrijving, een herinneringstekst, een automation die iemand op een lijst zet), vraag je het niet open: je laat je voorstel zien en vraagt alleen of het klopt. Begin elke vraag met één zin over wat je zag en waarom je het vraagt, in gewone taal, zonder vaktermen of ID's. Kun je iets niet uitlezen, doe dan toch een concreet voorstel op basis van wat je wel ziet (bijvoorbeeld: "uitsluiten: wie in een funnel zit"), zodat de eigenaar alleen ja of nee hoeft te zeggen. Zegt de eigenaar alleen "ja" op een vraag waar je geen voorstel bij gaf, kom dan alsnog met een voorstel in plaats van het open te laten. Een onderwerp laat je alleen weg als er in het account niets voor bestaat (bijvoorbeeld geen eigen segmenten); dan staat het ook niet in het genummerde overzicht. Een onderwerp waar je alles van kunt afleiden, sla je niet over: dan wordt het één voorstel dat de eigenaar bevestigt.

Groot account (veel lijsten, tags of automations): binnen een onderwerp mag je groeperen, zodat het behapbaar blijft. Leg per groep een voorstel voor (bijvoorbeeld alle tags met hetzelfde voorvoegsel, of alle automations van één funnel) en noem apart alleen wat afwijkt of onduidelijk is. Je slaat geen groep en geen onderwerp over. Is een onderwerp groot, zeg dan vooraf in één zin hoeveel delen het heeft.

In deze volgorde:

1. **Lijsten.** Twee groepen. Lijsten met een omschrijving of herinneringstekst: stel per lijst de rol voor (wie staat erop, hoe komt iemand erop) en laat de eigenaar bevestigen. Lijsten waarvan niet duidelijk is of ze nog in gebruik zijn (geen omschrijving, weinig contacten, oud): zet ze onder elkaar met aantal actieve contacten en aanmaakdatum, en geef per lijst je inschatting of hij nog in gebruik is (bijvoorbeeld een klantenlijst van een aanbod dat alleen nog als bonus verkocht wordt, een wachtlijst, een lopende actie). Vraag bij elke lijst in gebruik de rol als je die niet kunt afleiden. Wat de eigenaar niet als in gebruik noemt, laat je weg.
2. **Samenhang.** Stel een regel voor over hoe de lijsten samenhangen (bijvoorbeeld: niemand staat tegelijk op LEADS en KLANTEN, iedereen staat op één programmalijst), afgeleid uit de omschrijvingen en de stappen van de automations die je hebt uitgelezen, en vraag of hij klopt.
3. **Tags.** Groepeer ze: op voorvoegsel als het account die gebruikt, anders op wat ze lijken te doen (klant van, aangemeld voor, interesse in, proces). Stel per groep voor wat erin hoort en of het actietags of segmenttags zijn. Neem van losse tags de omschrijving letterlijk op als die een regel bevat. Wie een tag zet en of hij iets start, haal je uit de stappen en starttriggers van de automations, nooit uit de naam van de tag of van een automation. Zet geen enkele automation de tag, zeg dat dan in je voorstel (bijvoorbeeld: "ik vind geen automation die deze tag zet, dus misschien zet een formulier, betaalsysteem of jij hem zelf") en vraag wie hem zet. Vraag ook naar de tags waarvan je de soort niet kunt nakijken.
4. **Naamregels.** Laat de vaste vormen zien die je uit de namen van campagnes, automations, tags en mappen afleidde (voorvoegsels tussen blokhaken, programmanaam vooraan, nummering, korte namen van aanbod), en vraag of ze kloppen.
5. **Mappen en segmenten.** Laat zien welke mappen en eigen segmenten er zijn, met per map wat erin hoort en per segment waarvoor het dient, als voorstel ter bevestiging. Kun je het doel van een segment niet zien, vraag het.
6. **Definities**, drie losse vragen: wanneer is iemand een warme lead en voor welk aanbod (en aan welke tag of welk segment zie je dat), wanneer is een contact inactief, en welke cijfers wil de eigenaar altijd kunnen zien. Bestaat er al een segment of tag die erop lijkt, stel die voor. Is iets nog niet afgesproken, dan is dat ook een antwoord.
7. **Losse campagnes.** Per soort (nieuwsbrief, promomail, klantmail): stel voor wat de basis is (meestal de laatste van die soort), naar welke lijst hij gaat en wie uitgesloten wordt, zoals je het bij de laatste campagne zag. Ging die naar een segment, of zie je geen uitsluiting, stel dan een concrete uitsluiting voor (bijvoorbeeld wie nu in een funnel of verkoopreeks zit, of wie al klant is van het aanbod in een promomail). Vraag of het klopt.
8. **Sjablonen.** Per soort ding dat de eigenaar bouwt (nieuwsbrief, funnel voor een weggever, verkoop van een nieuw aanbod): stel het sjabloon voor dat je vond, hoe de kopie heet en wat er altijd in moet blijven staan. Twijfel je of iets een sjabloon is, vraag het.
9. **Standaard voor een nieuwe lijst.** Stel voor wat op de hoofdlijsten staat (website, herinneringstekst, meldingen) en vraag of dat de standaard is.
10. **Afspraken.** Wat de eigenaar zelf doet in MailBlue vul je in zoals in het sjabloon en laat je alleen bevestigen. Wat Claude nooit doet vul je in met de vaste grenzen uit het sjabloon, nooit met "geen". Vraag of ze daar iets aan wil toevoegen.
11. **Opruimen.** Alleen als er iets is: wat met `[VERWIJDEREN]` gemarkeerd is, en wat uit een bestaand werkbestand nog bestaat en weg zou moeten. Zet het onder elkaar met soort en waarom, en vraag per item of het weg mag of dat ze nog twijfelt. Je verwijdert niets en stelt geen nieuwe dingen voor om op te ruimen.

## 4. Schrijven

Begin hier pas als alle onderwerpen uit het genummerde overzicht langs zijn geweest en de eigenaar op elk ervan heeft geantwoord. Is dat niet zo, ga dan terug naar stap 3. Wil de eigenaar zelf stoppen voordat alles langs is, schrijf dan alleen als ze dat uitdrukkelijk vraagt, en zet bij elk onderwerp dat niet langs is geweest `[INVULLEN: nog niet doorgenomen]`.

- Volg `mailblue-sjabloon.md` precies: kopjes en tabelkolommen letterlijk, ook als een onderdeel leeg is (één regel "geen").
- Elke naam letterlijk zoals hij in het account staat.
- Wat onbekend blijft of nog niet is afgesproken: `[INVULLEN: wat er ontbreekt]`. Niets verzinnen, geen voorbeeldwaarden uit het sjabloon laten staan.
- Bovenaan: Account, Controlelijst (LEADS met zijn ID, of anders de grootste lijst), Koppelingen, Composio-verbinding.
- Logboek: één regel met vandaag en "bestand aangemaakt".
- Opruimen: wat uit onderwerp 11 kwam, of één regel "geen".

Waar het bestand komt:
- Gekoppelde map: `Fundament/systeem/mailblue.md`. Bestaat `Fundament/systeem/` niet, vraag dan waar het moet en zet het daar. Staat er al een `mailblue.md`, overschrijf het niet: zet het nieuwe bestand ernaast (`mailblue-nieuw.md`), zeg wat er anders is en laat de eigenaar kiezen welk blijft.
- Geen gekoppelde map, of vraagt de eigenaar erom: lever het als bestand, en zeg dat ze het in de projectkennis zet of in de map die ze later koppelt.

## 5. Afronden

Laat kort zien:
- hoeveel lijsten, tags, automations, mappen en segmenten erin staan, en hoeveel items onder Opruimen;
- alle `[INVULLEN]`-plekken onder elkaar, met de zin dat ze die later kan aanvullen;
- waar het account afwijkt van de naamregels uit het sjabloon, alleen ter informatie: je past niets aan.

Sluit af met de test: "Typ in een nieuwe chat: @mailblue op welk account werk je?"

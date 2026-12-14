# MailBlue werkbestand

<!--
Vast formaat voor mailblue.md van de plugin sj-mailblue.
Kopjes en tabelkolommen niet hernoemen of weglaten: de skill zoekt erop.
Een onderdeel dat de klant niet heeft: laat de tabel staan met één regel "geen".
Onbekend bij het invullen: [INVULLEN: wat er ontbreekt]. Niets verzinnen.
Alles tussen blokhaken met een uitleg erin vervang je; namen tussen blokhaken
zoals [KLANTEN] of [aanbod] zijn echte voorvoegsels en blijven staan.
Dit commentaarblok mag in het bestand van de klant blijven staan.
-->

Laatst bijgewerkt: [datum]
Account: [accountnaam].activehosted.com
Controlelijst: [naam van één lijst] (ID [id])
Koppelingen: [ActiveCampaign-koppeling / Composio / beide]
Composio-verbinding: [naam van de verbinding in Composio, of "n.v.t."]

Dit bestand beschrijft hoe mijn MailBlue is ingericht. Claude leest het aan het begin van elke opdracht in MailBlue en houdt zich eraan. Wat hier niet in staat, gebruikt Claude niet. Maakt Claude na mijn akkoord iets nieuws aan, dan volgt het de naamregels hieronder en komt het meteen in dit bestand.

## Logboek

- [datum]: bestand aangemaakt na het opschonen van het account.

## Opruimen

Wat ik zelf nog moet verwijderen in MailBlue, omdat Claude het niet mag of de koppeling het niet kan (campagnes, automations, lijsten, contacten, mappen). Claude zet het hier zodra het weg mag en haalt het eraf zodra het nagekeken weg is uit het account. Wat hier staat, gebruikt Claude niet meer.

| Wat | Soort | ID | Waarom weg | Status | Sinds |
|---|---|---|---|---|---|
| [naam zoals in MailBlue] | [campagne / automation / lijst / contact / map / tag / mailsjabloon] | [id] | [waarom het weg mag] | [mag weg / eerst bevestigen] | [datum] |

## Namen

Hoe elk aanbod, elke weggever en elk event overal in MailBlue heet, tot en met hoofdletters en spaties.

| Volledige naam | Naam in MailBlue | Wat het is |
|---|---|---|
| [volledige naam] | [naam of korte naam] | [aanbod / weggever / event / webinar] |

## Naamregels

| Wat | Opbouw | Voorbeeld |
|---|---|---|
| Lijst | [SOORT LIJST] Naam; hoofdlijsten LEADS, KLANTEN, NIEUWSBRIEF zonder voorvoegsel | [voorbeeld uit dit account] |
| Tag | [GROEP] Naam | [voorbeeld] |
| Automation | [SOORT] Naam | [voorbeeld] |
| Mail in een automation | [SOORT] Naam #nr \| Onderwerp | [voorbeeld] |
| Nieuwsbrief | [NIEUWSBRIEF] #nr \| Onderwerp | [voorbeeld] |
| Losse verkoopmail | [PROMOMAIL] Naam aanbod #nr \| Onderwerp | [voorbeeld] |
| Map | [aanbod] Naam of [soort] Naam, voorvoegsel in kleine letters | [voorbeeld] |
| Onderwerpregel klantmail | [Naam programma] Onderwerp | [voorbeeld] |

Eigen afwijkingen of aanvullingen:
- [bijv. extra voorvoegsel, of "geen"]

## Lijsten

| Lijst | ID | Wie staat erop | Hoe komt iemand erop | Na de reeks |
|---|---|---|---|---|
| LEADS | [id] | iedereen die nog nooit iets kocht | [formulier, automation] | blijft |
| KLANTEN | [id] | iedereen die ooit iets kocht | [automation] | blijft |
| NIEUWSBRIEF | [id] | wie zich zelf voor de nieuwsbrief inschreef | [formulier, opt-in] | blijft |
| [[KLANTEN] Naam aanbod] | [id] | [klanten van dit aanbod] | [automation] | blijft |
| [[FUNNEL] Naam weggever] | [id] | [wie deze weggever aanvroeg] | [formulier] | [blijft / wordt uitgeschreven] |

Standaard voor een nieuwe lijst:
- Website: [https://...]
- Herinneringstekst (waarom iemand deze mail krijgt): [bijv. "Je krijgt deze mail omdat je je hebt aangemeld voor ... op ..."]
- Melding bij inschrijven of afmelden naar: [e-mailadres, of "niemand"]
- Lijstbeschrijving: wie erop staat en hoe iemand erop komt

Regels:
- Niemand staat tegelijk op LEADS en KLANTEN: [PROCES] Lead > Klant regelt dat.
- De nieuwsbrief gaat alleen naar NIEUWSBRIEF.
- [eigen regel, of "geen"]

## Tags

Actietags zeggen wat iemand deed en mogen een automation starten. Segmenttags zeggen waar iemand nu staat en starten nooit iets.

Actietags:

| Tag | ID | Gezet door | Start automation |
|---|---|---|---|
| [[AANGEVRAAGD] Naam weggever] | [id] | [formulier] | [[BEVESTIGING] Naam weggever, [FUNNEL] Naam weggever / nee] |
| [[VERKOOP] Naam aanbod] | [id] | [betaalsysteem] | [[VERKOOP] Naam aanbod] |

Segmenttags:

| Tag | ID | Betekent | Gezet door |
|---|---|---|---|
| [[KLANT] Naam aanbod] | [id] | [klant van dit aanbod, nu of ooit] | [automation, handmatig] |
| [[LEAD] Naam aanbod] | [id] | [warm voor dit aanbod] | [automation] |

Regels:
- [bijv. [VERKOOP] gaat er na de automation weer af, of "geen"]

## Automations

| Automation | ID | Soort | Start op | Wat hij doet | Stuurt mail |
|---|---|---|---|---|---|
| [PROCES] Lead > Klant | [id] | PROCES | inschrijving op KLANTEN | schrijft uit van LEADS | nee |
| [[VERKOOP] Naam aanbod] | [id] | VERKOOP | [[VERKOOP] Naam aanbod] | [bevestiging, op KLANTEN en [KLANTEN]-lijst, [KLANT]-tag] | [ja, één] |

## Campagnes

Per soort losse campagne: hoe hij heet, waar een nieuwe op gebaseerd wordt en naar wie hij gaat.

| Soort | Naamregel | Basis voor een nieuwe | Lijst | Uitsluiten | Mappen |
|---|---|---|---|---|---|
| Nieuwsbrief | [NIEUWSBRIEF] #nr \| Onderwerp | [de vorige van dezelfde soort / het sjabloon onder Sjablonen] | NIEUWSBRIEF | [segment of tag, of "niemand"] | [soort] Nieuwsbrief, [aanbod] Algemeen |
| Promomail | [PROMOMAIL] Naam aanbod #nr \| Onderwerp | [de vorige van dezelfde soort voor dit aanbod] | [lijst] | [[KLANT] Naam aanbod] | [soort] Promotie, [aanbod] Naam aanbod |
| [Klantmail programma] | [naamregel] | [basis] | [[KLANTEN] Naam aanbod] | [niemand] | [mappen] |

## Sjablonen

Waar iets nieuws op gebaseerd wordt. Claude zegt in elk voorstel welk sjabloon het gebruikt en hoe de kopie heet. Een campagne kopieert Claude na mijn ja; een automation of mailsjabloon dupliceer of kies ik zelf in MailBlue.

| Wat je bouwt | Sjabloon | ID | Soort | Naam van de kopie | Vaste onderdelen |
|---|---|---|---|---|---|
| [Nieuwsbrief] | [naam van de campagne of het mailsjabloon] | [id] | [campagne / mailsjabloon] | [[NIEUWSBRIEF] #nr \| Onderwerp] | [bijv. vaste link onderaan, of "geen"] |
| [Funnel voor een weggever] | [naam van de automation] | [id] | automation | [[FUNNEL] Naam weggever] | [bijv. tags die de reeks zet, of "geen"] |
| [Verkoop van een nieuw aanbod] | [naam van de automation] | [id] | automation | [[VERKOOP] Naam aanbod] | [bijv. op KLANTEN en [KLANTEN]-lijst, [KLANT]-tag] |

Regels:
- Een sjabloon staat uit en blijft zoals het is: het wordt alleen gekopieerd, nooit gewijzigd of aangezet.
- [eigen regel, of "geen"]

## Mappen

| Map | ID | Wat erin hoort |
|---|---|---|
| [aanbod] Algemeen | [id] | alles wat niet over één aanbod gaat |
| [[aanbod] Naam aanbod] | [id] | [alles over dit aanbod] |
| [[soort] Nieuwsbrief] | [id] | [nieuwsbrieven] |

## Segmenten

| Segment | ID | Voorwaarde | Waarvoor |
|---|---|---|---|
| [CLAUDE] Unieke actieve contacten | [id] | [actief op een van de lijsten die meetellen] | totaal unieke contacten in de cijfers |
| [naam] | [id] | [voorwaarde] | [waarvoor] |

## Definities

- Warme lead voor [aanbod]: [actie]; te zien aan [tag of segment]. Of: [INVULLEN] als dit nog niet is afgesproken.
- Inactief contact: [bijv. geen klik in de laatste 6 maanden]; te zien aan [segment].
- Cijfers die ik wil zien: [bijv. klikratio per soort mail, aantal klanten per aanbod].

## Afspraken

Wat ik zelf doe in MailBlue:
- tekst in de designer plakken
- verzenden en inplannen
- mappen op campagnes zetten als ze niet meekwamen met de kopie
- automations aanzetten en uitzetten, dupliceren of aanmaken, de starttrigger zetten, stappen toevoegen
- bulkwijzigingen op lijsten en contacten
- campagnes, automations, lijsten en contacten verwijderen (Claude markeert en zet het onder Opruimen, ik verwijder; tags en stappen in een automation mag Claude verwijderen na mijn ja per item)

Wat Claude nooit doet:
- iets verzenden of inplannen, ook geen testmail zonder dat ik erom vraag
- een automation aan- of uitzetten
- campagnes, automations, lijsten of contacten verwijderen
- een sjabloon wijzigen of aanzetten
- tekst via de koppeling in een mail zetten, of de ingebouwde AI van MailBlue gebruiken
- iets aanmaken, wijzigen of op een contact zetten zonder mijn ja op een voorstel
- een lijst, tag of automation gebruiken die niet in dit bestand staat
- [eigen aanvulling, of niets]

Eigen afspraken:
- [bijv. "promomails nooit op vrijdag", of "geen"]

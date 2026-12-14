# Koppelingen en accountcontrole

Er zijn twee koppelingen met ActiveCampaign: de ActiveCampaign-koppeling (de connector in Claude) en Composio (toolkit ActiveCampaign). De eigenaar kan er één of allebei hebben. Bovenaan `mailblue.md` staat onder Koppelingen welke ze gebruikt.

De tools van beide koppelingen veranderen geregeld. Staat hieronder dat iets via de ene koppeling gaat, maar zie je dat de andere er een tool voor heeft, of andersom, gebruik dan wat er is. Kan het via geen van beide, zeg dat en geef aan wat de eigenaar in MailBlue zelf doet. Zoek in Composio een actie op met de zoekfunctie van Composio, met de opdracht in gewone woorden, en lees het schema voordat je hem gebruikt.

## Accountcontrole, voor de eerste call

Het juiste account staat in `mailblue.md` onder Account (bijvoorbeeld `naam.activehosted.com`), met daaronder een controlelijst: één lijst met naam en ID.

ActiveCampaign-koppeling:
1. Haal de accountinstellingen op (`get_activecampaign_account_settings`). Daarin staat de account-URL.
2. Vergelijk die met Account in `mailblue.md`. Gelijk: door. Anders: stop.

Composio:
1. Kijk welke ActiveCampaign-verbindingen er in Composio zijn. Staat in `mailblue.md` onder Composio-verbinding een naam, gebruik dan die verbinding bij elke call, nooit de standaardverbinding. Is er meer dan één verbinding en staat er geen naam, stop en vraag welke het is.
2. Toont de verbinding de account-URL of subdomein, vergelijk die met Account. Toont hij dat niet, doe dan één leescall op de lijsten en kijk of de controlelijst uit `mailblue.md` erin staat met precies die naam en dat ID. Klopt dat niet: stop.

Na een stop doe je geen calls meer op die koppeling, tot de eigenaar het heeft rechtgezet.

## Welke koppeling waarvoor

| Opdracht | Eerste keus | Let op |
|---|---|---|
| Lijsten met aantal actief ingeschreven contacten | ActiveCampaign-koppeling | Composio telt uitgeschreven contacten mee: filter op status actief |
| Contacten per lijst, tag of segment tellen | ActiveCampaign-koppeling | Met limit 1 staat het totaal in `meta.total`; per lijst of tag één call |
| Contact opzoeken op e-mail of naam, met lijsten, tags en automations | ActiveCampaign-koppeling | |
| Tags en lijsten oplijsten, met omschrijving | ActiveCampaign-koppeling | Lees de omschrijvingen mee: ze zijn de uitleg van wie het account inrichtte |
| Campagnes zoeken op naam of soort | ActiveCampaign-koppeling | |
| Campagnecijfers voor een periode | ActiveCampaign-koppeling, `run_campaign_performance_report` | Eén call voor alle campagnes in de periode |
| Automations lezen: opbouw, starttrigger, mails, cijfers | ActiveCampaign-koppeling; anders Composio (proxy op de automation, zijn triggers en zijn blokken) | Starttrigger en stappen altijd echt uitlezen, nooit afleiden uit de naam. Voorwaarde van een als/anders-blok: via het segment-ID in het blok |
| Nagaan wie een tag zet en of een tag iets start | Starttriggers en stappen van de automations | Vind je geen trigger of stap met die tag, zeg dat en vraag wie hem zet (formulier, betaalsysteem, andere app, de eigenaar) |
| Campagne dupliceren | ActiveCampaign-koppeling, `duplicate_campaign` | Niet `copy_campaign` met wijzigingen: dat is de ingebouwde AI |
| Campagne hernoemen | ActiveCampaign-koppeling, `update_campaign` (veld name); anders Composio | Alleen de interne naam; onderwerp en tekst plakt de eigenaar |
| Totaal unieke contacten uit een segment | Composio, segment doorrekenen met page size 1 | Het aantal staat in het totaal van de pagina |
| Tag op een contact zetten of weghalen | ActiveCampaign-koppeling of Composio | Schrijfactie: eerst voorleggen, zeg of de tag iets start |
| Contact in of uit een automation zetten | ActiveCampaign-koppeling of Composio | Schrijfactie: eerst voorleggen |
| Tag aanmaken, omschrijving van een tag schrijven | ActiveCampaign-koppeling (`create_contact_tag`) of Composio | Bij een omschrijving eerst naam en type ophalen en ongewijzigd meesturen |
| Lijst aanmaken | ActiveCampaign-koppeling (`create_list`) of Composio | Herinneringstekst (`sender_reminder`), website (`sender_url`) en meldingen meteen meegeven, volgens de standaard in `mailblue.md`. De lijstbeschrijving kan via geen van beide: geef de tekst, de eigenaar zet hem in Lijsten, pijltje naast Importeer contacten, Bewerken |
| Map (label) aanmaken en op een automation zetten | Composio (proxy: `/api/3/labels`, `/api/3/automationLabels`) | Op een campagne kan het niet: de eigenaar doet dat in bulk |
| Segment aanmaken of doorrekenen | Composio | |
| Automation hernoemen | Composio (proxy, automation) of de ActiveCampaign-koppeling als die een tool heeft | |
| Bestaande stap wijzigen of verwijderen (wachttijd, lijst, tag) | Composio (proxy op het blok) | Altijd het volledige blok meesturen; verwijderen na een losse ja per stap; staat de automation aan, losse ja |
| Voorwaarde van een als/anders-blok lezen | Composio, segment ophalen met het segment-ID uit het blok | |
| Tag verwijderen | Composio | Na een losse ja per tag, en pas na de gebruikscheck |
| Nakijken of iets van de lijst Opruimen weg is | ActiveCampaign-koppeling of Composio, ophalen op ID | Niet gevonden is weg. Kun je een soort niet ophalen (bijvoorbeeld een map), zeg dat en vraag het |

## Wat via geen van beide gebeurt

De eigenaar doet zelf in MailBlue: tekst in de designer plakken, verzenden en inplannen, een map op een campagne zetten (mappen komen wel mee bij dupliceren), een automation dupliceren, aanmaken, aan- of uitzetten, de starttrigger zetten, een stap toevoegen of een als/anders-voorwaarde wijzigen, stappen van externe apps instellen, bulkwijzigingen op lijsten en contacten, en campagnes, automations, lijsten en contacten verwijderen.

## Vaste dingen

- Zoek voor elke schrijfactie de lijst, tag, map of campagne op naam op en gebruik het ID uit dat antwoord.
- Een link naar een automation: `https://<account>/series/<id>`. Naar een campagne: open het overzicht Campagnes en zoek op de naam.
- Controleer de tijdzone in de accountinstellingen voordat je verzendtijden noemt.

De AI-bewerking van de ActiveCampaign-koppeling (ActiveIntelligence, `edit_automation`, `generate_automation`, `copy_campaign` met wijzigingen) gebruik je niet.

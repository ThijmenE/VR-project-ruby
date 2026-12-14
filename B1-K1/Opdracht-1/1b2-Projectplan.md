# Projectplan

Versienummer : 1.5

Auteur : Thijmen, Marijn

Studentnummer : 0266883, 0265825

Klas : 24SDG

Datum : 2026-12-14

<div style="page-break-after: always;"></div>

## Versiebeheer

| Datum      | Versie | Wie | Wijzigingen |
| ---------- | ------ | --- | ----------- |
| 2026-10-02 | 1.0    | Thijmen | Projectplan ingevuld |
| 2026-10-02 | 1.0    | Marijn  | Projectplan ingevuld |
| 2026-10-27 | 1.1    | Marijn  | Afwijkingen ingevuld |
| 2026-10-29 | 1.2    | Thijmen | Uitleg opdrachtgever verbeterd|
| 2026-10-27 | 1.3    | Marijn  | Datums toegevoegd aan afwijkingen|
| 2026-11-10 | 1.4    | Thijmen | meer afwijkingen ingevuld|
| 2026-11-12 | 1.5    | Marijn  | Spelfouten en interpunctie verbeterd|
| 2026-12-14 | 1.5    | Marijn  | Afwijkingen playtest 2 ingevuld|

<div style="page-break-after: always;"></div>

## Inhoudsopgave

- [Projectplan](#projectplan)
  - [Versiebeheer](#versiebeheer)
  - [Inhoudsopgave](#inhoudsopgave)
  - [Inleiding](#inleiding)
    - [Over dit document](#over-dit-document)
    - [Over het project en de opdrachtgever](#over-het-project-en-de-opdrachtgever)
  - [Betrokkenen](#betrokkenen)
  - [Projectgrenzen](#projectgrenzen)
  - [Prioriteiten](#prioriteiten)
  - [Planning](#planning)
  - [Afwijkingen](#afwijkingen)

<div style="page-break-after: always;"></div>

## Inleiding

### Over dit document

In dit document wordt inzicht gegeven over de verschillende technieken die gebruikt gaan worden tijdens het ontwikkelen van de applicatie.

### Over het project en de opdrachtgever

De opdrachtgever van ons project is Marjan de Jonge van Ruby Campus. Je kunt bij Ruby terecht met vragen over wat digitale ontwikkeling voor jou kan betekenen. Bij Ruby ondersteunen zij ondernemers met advies om processen te verbeteren, hun bereik te vergroten en kansen te benutten. Daarnaast krijgen studenten opdrachten om hun digitale vaardigheden te verbeteren. Zo heeft Ruby bijvoorbeeld een workshop georganiseerd over het werken met AI en is bij Ruby de toeristische databank Touripedia gelanceerd.

## Betrokkenen

Thijmen: Projectleider, programmeur, modelleur, +31682009171, taeggens@st.noorderpoort.nl

Marijn: Notulist, programmeur, modelleur, aanspreekpunt, +31633677013, mlubbers5@st.noorderpoort.nl

## Projectgrenzen

Na afronding krijgt Ruby het project, waarna er geen updates worden geleverd, tenzij zich een gamebrekende fout voordoet. Er worden geen transacties voor echt geld toegevoegd. De game is bedoeld voor kortdurend gebruik, dus worden geen uitbreidingen toegevoegd. Omdat de game voor jonge kinderen is ontwikkeld, bevat deze geen realistisch geweld of seksuele onderwerpen.

## Prioriteiten

Must have
- : Basic movement
- : Robot maker machine
- : Robot personalities/talking
- : UI

Should have
- : Inrichting kinderkamer
- : Minigames
- : Robot animaties

Could have
- : Score tracking in minigames
- : Meer expressieve robot

Won't have (now)
- : Grotere map/meerdere kamers
- : Meer robot onderdelen en accessoires

## Planning

https://github.com/users/ThijmenE/projects/6/views/3

## Afwijkingen

Wij hebben het project staan voor 4 weken maar we hebben de planning gebaseerd op 3 weken. Als we dan nog uitlopen, is er alsnog niks aan de hand.

2026-10-21 - Bij het dartbord zijn we langer bezig geweest dan verwacht. Het gooien van de pijlen kostte ons al enige tijd. De dartpijlen moesten met behulp van Kinematic aan het bord blijven plakken, maar ze kwamen niet met de punt naar voren terecht. Daarom hebben we een script gemaakt dat de dartpijl draait en met de punt naar voren in het dartbord laat komen. Hiervoor hebben we twee uur extra nodig gehad, zonder problemen met het tijdsbestek.

2026-10-21 - Menu UI was eerder af dan we hadden verwacht. We verwachtten er twee tot vier uur mee bezig te zijn, maar het werd uiteindelijk maar één tot twee uur. Geen issues gehad tijdens het maken van de UI.

2026-10-21 - Voor de bowlingminigame hadden we één tot twee uur ingepland. We kregen een belangrijk probleem met de bowlingbal, omdat deze zich niet realistisch gedroeg. Daarom hebben we een script gemaakt dat de bal op een geschikte snelheid houdt en laag laat rollen. Voorheen kon de speler de bal gemakkelijk omhoog gooien, maar nu wordt de hoogte beperkt. We hebben geen extra tijd aan de bowlingminigame verloren.

2026-10-21 - Bij de basketbalminigame hadden we 30 tot 60 minuten ingepland, maar dat duurde iets langer. Wij hebben de minigame snel afgewerkt, maar later nog bijgewerkt. We hebben een cooldown op de score toegevoegd om vals spelen te voorkomen en textures aan de ballen toegevoegd.

2026-10-21 - De resetknop werkte direct goed. We wilden nog dat spelers de knop in-game met hun hand konden indrukken, wat iets langer duurde dan verwacht.

2026-10-21 - De blokspawner heeft langer geduurd dan verwacht. We hadden een gebruikersinterface gemaakt om blokken te spawnen en deze aan de hand van de speler gekoppeld. Een andere interface op dezelfde plek zorgde ervoor dat de gebruikersinterfaces elkaar overlapten. Daarnaast hadden we een cooldown op de spawner ingesteld om spammen te voorkomen. Wanneer een speler het menu opende, een blok spawnde en het menu direct weer sloot, bleef het script vastlopen. Hierdoor hebben we veel tijd verloren.

2026-10-21 - De tutorial hadden we aan de hand van de speler gekoppeld. Dit veroorzaakte problemen met de blokspawner: wanneer beide werden geactiveerd, overlapten ze. Ook liepen de UI-kaarten onjuist door de scène. Dit kwam doordat een instelling in de Inspector niet overeenkwam met onze aanpassingen. Uiteindelijk kostte dit ons geen extra tijd.

2026-10-21 - Bij de prullenbak konden we eerst de bouwblokken niet verwijderen doordat de instellingen van de blokken niet juist waren. Dit kostte ons iets meer tijd dan gepland.

2026-10-25 - De robotmachine kwam iets later af dan op de planning en heeft op 2026-11-04 nog toevoegingen gekregen, zodat het beter werkt met het robotpraten en modellen met meerdere meshfilters of kleuren.

2026-11-06 - Bouwblokken hadden de hele tijd collisionproblemen, waardoor ze makkelijk in elkaar vast konden komen te zitten of heel snel over andere objecten heen gleden. De bouwblokken zijn nu automatisch aan je hand vast en gaan door objecten in de buurt heen, waardoor je de blokken weer los krijgt als ze ergens vast komen te zitten. Ook bevriezen de blokken na een seconde zodra de rotatie en de positie van de blokken heel weinig veranderen.

2026-10-28 | 2026-11-10 - Begonnen met het maken van een testmodel voor de robotmachine om te zien of alles goed werkte. Later zijn we met het echte model gaan werken, wat veel tijd kostte om de grootte en rotatie goed te krijgen. Daarna zijn we bezig geweest met hoeden en brillen om hier de rotatie en grootte goed op te krijgen.

2026-10-28 | 2026-11-10 - Robotanimaties zijn weggehaald, omdat het niet goed kan werken met de manier waarop de robot machine is gemaakt.

2026-11-2 - Het praten van de robot is afgekomen voor alle minigames, maar de zinnen voor het gooien, schudden en vallen was eerst stilgezet, omdat we eerst belangrijkere dingen af wilden krijgen, zoals de robot machine zelf helemaal klaar en de bouwblokken.

2026-12-09 - Tijdens playtest 2 werd de robot gebouwt, maar hij werd bij een tester ontzichtbaar. We moeten nog onderzoeken waarom dit is gebeurd.

2026-12-09 - Tijdens de playtest werd er nog na aanpassingen nogsteeds vals gespeeld in het baskteballen. Check maken of de speler de bal nog in zijn handen heeft of afstand tussen bal en speler checken.

2026-12-09 - Een tester had game objecten door de muur heen gedrukt. Dus muren dikker maken en voor het raam een ontzichtbare box maken.
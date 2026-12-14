# Verbetervoorstellen

Versienummer : 1

Auteur : Thijmen, Marijn

Studentnummer : 0266883, 0265825

Klas : 24SDG

Datum : 2026-12-14

<div style="page-break-after: always;"></div>

## Versiebeheer

| Datum      | Versie | Wie | Wijzigingen |
| ---------- | ------ | --- | ----------- |
| 2026-11-16 | 1.0    | Thijmen | Verbetervoorstellen op basis van de testen ingevuld |
| 2026-11-16 | 1.0    | Marijn | Verbetervoorstellen op basis van oplevering en reflectie ingevuld + geholpen met verbetervoorstellen testen |
| 2026-12-14 | 1.2    | Marijn | Verbetervoorstellen playtest 2 ingevuld|

<div style="page-break-after: always;"></div>

## Inhoudsopgave

- [Verbetervoorstellen op basis van je testen](#verbetervoorstellen-op-basis-van-je-testen)
- [Verbetervoorstellen op basis van je oplevering](#verbetervoorstellen-op-basis-van-je-oplevering)
- [Verbetervoorstellen op basis van je reflectie](#verbetervoorstellen-op-basis-van-je-reflectie)
- [Planning verbetervoorstellen](#planning-verbetervoorstellen)

## Verbetervoorstellen op basis van je testen

Dingen die wij nog moeten aanpassen en hoe wij dat gaan doen:

### Box Colliders (Clipping Issue)

Probleem: Bouwblokken gaan vaak gemakkelijk door elkaar of door de spelomgeving heen.

Oplossing:

• Zet de Collision Detection van de Rigidbody op Continuous (of Continuous Dynamic voor bewegende objecten).
• Implementeer een script dat de status bewaakt: zodra een blok één seconde stil ligt, wordt de Rigidbody op Kinematic gezet. Dit stopt alle physics-berekeningen en voorkomt doorzakken.
• Zodra de speler het blok opnieuw oppakt, wordt de Kinematic-modus direct uitgeschakeld.

Dit zorgt ervoor dat blokken die stil liggen niet meer kunnen bewegen tenzij ze worden opgepakt door de speler.

| Titel              | Box Colliders (Clipping Issue) |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Dingen kunnen bouwen                |
| Zodat ik...        | Kan bouwen met blokken              |
| Prioriteit         | Gemiddeld                           |
| Acceptatiecriteria | De bouwblokken bevriezen wanneer ze een seconde stil staan en glijden niet raar over elkaar heen wanneer ze op elkaar gezet worden |
| Scenario           | De gebruiker bouwt met blokken en wanneer ze elkaar aanraken glijden ze niet raar over elkaar heen |
| Bijzonderheden     | n.v.t                               |

### Basketbal Score (Infinite Points Exploit)

Probleem: Spelers kunnen de bal vasthouden en handmatig door de basket heen en weer bewegen om oneindig veel punten te scoren.

Oplossing:

• Snap-to-hand: Wanneer de bal wordt opgepakt, wordt deze direct naar de hand van de speler verplaatst, zonder merkbare afstand of afwijking. Zo wordt het spelen eenvoudiger en kun je niet vals spelen.
• Scorecooldown: Plaats een cooldown van ongeveer 1,5 tot 2 seconden op de trigger van de basket, zodat er niet direct achter elkaar punten worden geregistreerd.

Dit zorgt ervoor dat je niet kunt valsspelen en dat het spelen makkelijker is.

| Titel              | Basketbal Score (Infinite Points Exploit) |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Basketbal kunnen spelen             |
| Zodat ik...        | Punten kan scoren en reacties krijgen van mijn robot |
| Prioriteit         | Hoog                                |
| Acceptatiecriteria | Een basketbalring die eens per seconde een punt kan toevoegen aan je score |
| Scenario           | De gebruiker pakt de basketbal op en gooit hem door de ring en krijgt een punt erbij |
| Bijzonderheden     | n.v.t                               |

### Darten (Verkeerde Grip & Logica)

Probleem: De pijl wordt bij de punt vastgepakt met de flight (achterkant) omhoog, waardoor deze vaak achterstevoren in het dartbord belandt.

Oplossing:

• Pas de lokale positie en rotatie-offset van de pijl aan, zodat deze goed in de hand ligt en nauwkeurig naar het bord kan worden gegooid.
• Zorg ervoor dat het rotatie-ankerpunt de pijl horizontaal in de hand houdt, met de punt naar voren gericht. Hierdoor komt de pijl vaker met de juiste kant op het bord.

Dit zorgt ervoor dat de pijltjes goed naar het bord vliegen en met de punt in het bord landen.

| Titel              | Darten (Verkeerde Grip & Logica) |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Een dartpijltje met de punt in een bord kunnen gooien |
| Zodat ik...        | Goed kan zien waar in het bord mijn pijltje terechtkomt |
| Prioriteit         | Hoog                                |
| Acceptatiecriteria | De dartpijltjes komen binnen de ingestelde afstand steeds met de punt in het bord terecht en worden goed in de hand vastgehouden |
| Scenario           | De gebruiker pakt een pijltje op en gooit het naar het bord. Het pijltje richt zich en landt met de punt naar het bord. |
| Bijzonderheden     | n.v.t                               |

### Bowlingbal (Physics Balans)

Probleem: De bal stijgt te snel op bij het gooien, waardoor spelers over de pins heen gooien in plaats van ertegenaan.

Oplossing:

• Hoogte-cap: Begrens de maximale Y-waarde (hoogte) van de bowlingbal-velocity of positie zodra deze gegooid wordt.
• Berekening: De maximale hoogte wordt gecapped op 5% van de huidige maximale hoogte, zodat de bal strak over de baan blijft rollen en niet zo hoog de lucht in gaat.

Dit voorkomt dat de bal te hoog wordt gegooid, waardoor de werpbeweging beter op echt bowlen lijkt.

| Titel              | Bowlingbal (Physics Balans) |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Een realistische bowl ervaring      |
| Zodat ik...        | In de game goed kan bowlen          |
| Prioriteit         | hoog                                |
| Acceptatiecriteria | Wanneer de bowlingbal omhoog wordt gegooid, wordt de hoogte beperkt tot 10% van de normale hoogte. Zo is de beweging beter in overeenstemming met de zwaartekracht. |
| Scenario           | De gebruiker gooit de bowlingbal met een goede bowlingbeweging. De bal gaat in VR niet te hoog, maar valt snel weer naar beneden door de ingestelde hoogtelimiet. |
| Bijzonderheden     | n.v.t                               |

### Tutorial Menu

Probleem: Spelers moeten direct weten hoe ze de tutorial kunnen overslaan als ze de game al kennen of willen spelen zonder tutorial.

Oplossing:

• Zorg dat het tutorialsvenster automatisch wordt geopend wanneer de game start.

• Plaats op het eerste kaart- of UI-scherm een duidelijke knop of instructie waarmee spelers de tutorial direct kunnen sluiten.

Dit zorgt ervoor dat de speler direct de uitleg kan lezen of sluiten en weet welke knoppen op de controller een functie hebben.

| Titel              | Tutorial Menu |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Kunnen zien wat ik kan doen in de game |
| Zodat ik...        | Weet wat er te doen is en welke knoppen welke functie hebben |
| Prioriteit         | Gemiddeld                           |
| Acceptatiecriteria | Wanneer de speler de game start, ziet deze op de linkercontroller een menu met uitleg |
| Scenario           | De speler start de game en ziet direct op de linkercontroller uitleg over de mogelijkheden. De speler leest deze of sluit de uitleg direct af via het eerste scherm |
| Bijzonderheden     | n.v.t                               |

### Muren dikker maken

Probleem: De speler kan onderdelen door de muren en door het raam heen duwen.

Oplossing:

• De muren dikker maken, zodat de speler het niet er door heen kan duwen.

Dit zorgt ervoor dat de game objecten niet meer kwijt kunnen

| Titel              | Muren dikker maken                  |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Kunnen spelen met gameobject zonder de kwijt de kunnen raken door de muur |
| Zodat ik...        | Kan blijven spelen met de game objecten |
| Prioriteit         | Laag                                |
| Acceptatiecriteria | De speler kan de onderdelen niet meer door de muur of het raam duwen |
| Scenario           | De gebruiker pakt een game object en kan het niet uit de kamer duwen |
| Bijzonderheden     | n.v.t                               |

### Robot onzichtbaar

Probleem: De speler kan een robot bouwen maar die kan onzichtbaar zijn

Oplossing:

• Moeten nog een oplossing vinden


| Titel              | Onzichtbare robot                   |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | Een robot maken                     |
| Zodat ik...        | Een robot zelf in elkaar kan zetten met mijn eigen onderdelen |
| Prioriteit         | Hoog                                |
| Acceptatiecriteria | De gemaakte robot moet zichtbaar zijn met de geselecteerde onderdelen |
| Scenario           | Een gebruiker stopt robot onderdelen in de machine en drukt op een knop en daarna verschijnt er een robot met de in de machine gestopte onderdelen |
| Bijzonderheden     | n.v.t                               |

### Basketbal valsspelen

Probleem: De speler kan nog valsspelen met het basketballen

Oplossing:

• Check maken of de speler de bal nog in zijn hand heeft of een check maken met de afstand tussen de bal en de speler


| Titel              | Basketbal valsspelen                |
| ------------------ | ----------------------------------- |
| Als een...         | Gebruiker                           |
| Wil ik...          | In VR met een bal kunnen gooien door een basketbal net |
| Zodat ik...        | Punten kan scoren zodat de robot doorop reageert |
| Prioriteit         | Gemiddeld                           |
| Acceptatiecriteria | Gebruiker kan basketbal door basketbal net gooien|
| Scenario           | Gebruiker gooit de bal in de basketbal net |
| Bijzonderheden     | n.v.t                               |

## Verbetervoorstellen op basis van je oplevering

Er was geen verbetervoorstel voor ons project van de opdrachtgever.
Bewijs is te zien in de eindpresentatie video.

## Verbetervoorstellen op basis van je reflectie

In het volgende project willen we beter feedback geven aan elkaar. Tijdens de stand-ups hebben we elkaar te weinig aangesproken op de werkzaamheden en mogelijke verbeterpunten. Daarom geven we in elk volgend project tijdens elke daily stand-up elkaar korte feedback.

Ook willen we het tijdgebruik verbeteren, omdat we aan het einde van de dag minder productief zijn dan in de ochtend. We plannen daarom grote features in de ochtend. Wanneer de concentratie afneemt, werken we aan kleinere taken, zodat we gedurende de hele dag productief blijven.

## Planning verbetervoorstellen

Plan je verbetervoorstellen in. Maak een tabel met de volgende kolommen:
| Volgnr | Verbetervoorstel | Prioriteit | Verantwoordelijke | Deadline | tijd | Status |
|--------|------------------|------------|-------------------|----------|------|--------|
|1 | Box Colliders (Clipping Issue)            | Gemiddeld | Thijmen | 2026-10-27 | 2u | in planning |
|2 | Basketbal Score (Infinite Points Exploit) | hoog      | Marijn  | 2026-10-23 | 1u | in planning |
|3 | Darten (Verkeerde Grip & Logica)          | Hoog      | Marijn  | 2026-10-23 | 3u | in planning |
|4 | Bowlingbal (Physics Balans)               | Hoog      | Marijn  | 2026-10-23 | 1u | in planning |
|5 | Tutorial Menu                             | Gemiddeld | Marijn  | 2026-10-23 | 1u | in planning |
|6 | Muren dikker maken                        | Laag      | Marijn  | 2026-12-19 | 1u | in planning |
|6 | Robot onzichtbaar                         | Hoog      | Thijmen | 2026-12-19 | 4u | in planning |
|6 | Basketbal valsspelen                      | Gemiddeld | Marijn  | 2026-12-19 | 1u | in planning |

Alle voorstellen staan in de planning:
![Planning-bewijs](../Opdracht-4//Fotos/Planning-bewijs.png)
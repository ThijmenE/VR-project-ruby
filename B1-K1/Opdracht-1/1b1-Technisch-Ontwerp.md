# Technisch Ontwerp

Versienummer : 1.3

Auteur : Thijmen, Marijn

Studentnummer : 0266883, 0265825

Klas : 24SDG

Datum : 2026-11-16

<div style="page-break-after: always;"></div>

## Versiebeheer

| Datum      | Versie | Wie | Wijzigingen |
| ---------- | ------ | --- | ----------- |
| 2026-10-05 | 1.0    | Thijmen | functioneel ontwerp ingevuld |
| 2026-10-05 | 1.0    | Marijn  | functioneel ontwerp ingevuld |
| 2026-10-29 | 1.1    | Thijmen | Uitleg opdrachtgever verbeterd |
| 2026-11-12 | 1.2    | Marijn  | Spelfouten en interpunctie verbeterd |
| 2026-11-16 | 1.3    | Marijn  | Nieuwe UML Charts toegevoegd |
| 2026-11-16 | 1.3    | Thijmen | Uitleg van eigen UML diagrammen toegevoegd |

<div style="page-break-after: always;"></div>

## Inhoudsopgave

- [Technisch Ontwerp](#technisch-ontwerp)
  - [Versiebeheer](#versiebeheer)
  - [Inhoudsopgave](#inhoudsopgave)
  - [Inleiding](#inleiding)
    - [Over dit document](#over-dit-document)
    - [Over het project en de opdrachtgever](#over-het-project-en-de-opdrachtgever)
  - [Applicatie componenten](#applicatie-componenten)
  - [Ontwerp](#ontwerp)
    - [Ontwerp van gegevens](#ontwerp-van-gegevens)
    - [Programmalogica](#programmalogica)
    - [User interface](#user-interface)
  - [Software en techniek](#software-en-techniek)
  - [Onderbouwing](#onderbouwing)

<div style="page-break-after: always;"></div>

## Inleiding

### Over dit document

In dit document wordt inzicht gegeven over de verschillende technieken die gebruikt gaan worden tijdens het ontwikkelen van de applicatie.

### Over het project en de opdrachtgever

De opdrachtgever van ons project is Marjan de Jonge van Ruby Campus. Je kunt bij Ruby terecht met vragen over wat digitale ontwikkeling voor jou kan betekenen. Bij Ruby ondersteunen zij ondernemers met advies om processen te verbeteren, hun bereik te vergroten en kansen te benutten. Daarnaast krijgen studenten opdrachten om hun digitale vaardigheden te verbeteren. Zo heeft Ruby bijvoorbeeld een workshop georganiseerd over het werken met AI en is bij Ruby de toeristische databank Touripedia gelanceerd.

## UML Diagrammen
![UML-Chart-Robot-Interactionsoud](../Opdracht-1/Fotos/ThijmenUMLChartRobotMakerMachineOud.png)

Dit is het oude UML-diagram. In dit ontwerp wilde ik alle onderdelen koppelen via aparte scripts. Tijdens het ontwikkelen ontdekte ik dat ik de GameObjects direct aan elkaar kon koppelen. De onderdelen nemen hun mesh en kleur vervolgens over op de robot.

![UML-Chart-Robot-Interactionsnieuw](../Opdracht-1//Fotos/ThijmenUMLChartRobotMachineNieuw.png)

Dit is het nieuwe UML-diagram. Hier zie je dat alle robotonderdelen als GameObjects in één script zijn gekoppeld, waardoor de mesh en kleur gemakkelijk naar de robot kunnen worden overgezet. De mesh en kleur worden als onderliggende object uit de Socket Interactors (een script uit de Unity VR-bibliotheek) opgehaald en vervolgens op het doelobject geplaatst.

![UMLChartRobotMakerMachineoud](../Opdracht-1/Fotos/MarijnUMLChartRobotInteractionsoud.png)

Dit is het oude UML-diagram. In dit ontwerp zijn alle onderdelen los van elkaar gemaakt. Tijdens het coderen ontdekte ik dat dit eenvoudiger kon door de dialogen van de robot en de tekst die bij de minigames hoort in één script te verwerken. Hierdoor stonden de functies samen in één script. Wij hebben tijdens het project ook besloten geen robotanimaties te gebruiken.

![UMLChartRobotMakerMachinenieuw](../Opdracht-1//Fotos/MarijnUMLChartRobotInteractionsnieuw.png)

Dit is het nieuwe UML-diagram. Ik heb drie aparte scripts gemaakt voor het praten van de robot: RobotText, DialogueManager en Dialogue. Aan de RobotButton van Thijmen heb ik de persoonlijkheid toegevoegd. Het nieuwe diagram is overzichtelijker dan het vorige ontwerp.

## Software en techniek

Wij werken met Unity Editor versie 6000.4.3f1. Achter alle methods willen we opmerkingen plaatsen, zodat later duidelijk is wat de code doet. Wij programmeren met camelCase. In onze GitHub-repository maken we voor elke feature een aparte branch aan. Een groepsgenoot test de code eerst op die branch voordat deze naar de main-branch wordt gemerged.

## Onderbouwing

In onze ontwerpkeuzes is de haalbaarheid goed te doen. Wij hebben user stories gemaakt voor onze planning, waar een duidelijke tijdsindicatie bij staat.

Er zijn geen problemen met privacy, omdat er geen data wordt gevraagd van de gebruiker en de game lokaal wordt gelanceerd.

In ons project hebben we geen securityproblemen, omdat de game lokaal wordt gelanceerd en er geen data wordt opgeslagen.

Ons project voldoet aan de eisen van de AVG en de OWASP Top 10.
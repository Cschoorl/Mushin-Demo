# Plan

Korte versie van de werkvolgorde uit het werkpaper (https://claude.ai/artifact/3WKEpnw3NbpEJna44qjA9Z), bijgewerkt op 2026-12-20. Bij verschil geldt het werkpaper.

Ga pas door naar de volgende stap als het resultaat van de vorige er is. Elke stap levert een getal op, geen indruk.

## Werkvolgorde

1. **Basis.** Veiligheidslimieten, logboek en beide camera's werkend. Door als de arm veilig beweegt en elke poging wordt gelogd.
2. **Modelkeuze.** MolmoAct2, π0.5 en Ash-Droid pakken hetzelfde blok, met dezelfde data en 50 pogingen per model. Door als het beste model is gekozen.
3. **Grijpdemo.** Een simpel object pakken op een gesproken of getypte opdracht. Door als de hele flow werkt, van opdracht tot greep.
4. **Eerste verhuizing.** Overzichtscamera 10 cm verschuiven, vooraf het slagingspercentage voorspellen en daarna meten. Door als voorspelling en meting naast elkaar in het logboek staan.
5. **Voorspellen en voelen.** Slagingspercentage meten met en zonder greepscore, feedbackmodel en testlift. Helpt een onderdeel niet, dan gaat het eruit.
6. **Simulatieproef.** In één à twee weken één skill in tien veranderde werkcellen in Isaac Lab. Door als het verhuismodel wint van het kale simulatiepercentage.
7. **Echte arm.** De kleine benchmark draaien. Klaar als aan de publicatie-eisen is voldaan.
8. **Bloem.** De grijpdemo herhalen met een dikke, droge steel of een bloem in een strakke hoes.

De eerste verhuizing staat bewust vroeg. Die test de kernhypothese al in het klein, voordat er veel in de demo is gebouwd.

## Benchmark

- **Klein:** 2 skills in 10 veranderde werkcellen, 20 pogingen per combinatie: 400 pogingen op een echte arm.
- **Volledig:** 5 skills in 20 werkcellen, 20 pogingen per combinatie: 2.000 pogingen.
- Train- en testdata worden gesplitst op hele werkcellen, niet op losse pogingen. Een deel van de testantwoorden blijft dicht.

## Wat we meten

- Hoe ver de voorspelling van het echte slagingspercentage af zit.
- Hoe vaak het model zegt dat verhuizen kan terwijl de skill daarna mislukt (valse vrijgave). Dit weegt het zwaarst.
- Hoeveel echte tests nodig zijn voor dezelfde zekerheid als 100 gewone metingen. Doel: ongeveer 10.

## Baselines

Het verhuismodel moet winnen van deze simpele voorspellers, anders is het niet nodig:

- het slagingspercentage uit de simulatie van de nieuwe werkcel
- het slagingspercentage uit de oude werkcel
- een checklist van wijzigingen plus 10 echte tests

## Wanneer we publiceren

Dit zijn de publicatie-eisen van stap 7:

- Het model verslaat de baselines op werkcellen die het nooit zag.
- Het is getest op minstens één echte arm.
- Iemand anders krijgt het werkend met alleen de README.
- De beperkingen staan er eerlijk bij.

Wint het model niet, dan publiceren we alleen de benchmark, met ons model als eerste baseline. Het eerste succesdoel is dat drie mensen buiten ons netwerk hun eigen model op de benchmark draaien; GitHub-sterren zijn bijvangst.

## Getallen zijn voorstellen

Alle getallen en criteria hierboven (50 pogingen per model, maximaal 3 feedbackrondes, de omvang van de benchmark, het doel van 10 tests) zijn voorstellen, tot ze in het werkpaper onder "Besloten" staan.

## Planning

Er zijn nog geen data per stap. Wanneer de demo af moet zijn staat in het werkpaper onder "Nog te beslissen". De weekplanning van de bureaudemo (simdemo 15 januari, volledige demo 29 januari 2027) is vervallen.

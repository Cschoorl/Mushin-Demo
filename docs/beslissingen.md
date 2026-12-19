# Beslissingen

Elke keuze met gevolgen. Nieuwste bovenaan. Formaat: datum · besluit · waarom · alternatief.

Het werkpaper is de bron van waarheid (https://claude.ai/artifact/3WKEpnw3NbpEJna44qjA9Z). Dit bestand volgt het werkpaper en voegt de technische keuzes van de repo toe.

## Genomen

- **2026-12-18 · Het werkpaper is de bron van waarheid.** Het scope-document en de Engelse versie zijn archief.
- **2026-12-18 · Eerst een simpel object, daarna bloemen.** Waarom: bloemen zijn zacht en wisselend, en dat modelleert simulatie slecht.
- **2026-12-18 · Het verhuismodel is de kern; de grijpdemo is het middel om het te testen.** Waarom: grijpen met een open VLA op een goedkope arm kunnen anderen al.
- **2026-12-18 · Veiligheidslimieten staan los van de AI** en kunnen niet door een model worden omzeild.
- **2026-12-18 · Elke poging wordt vanaf dag één gelogd**, ook de mislukte.
- **2026-12-18 · Open en dicht.** Open: gewichten en code van het verhuismodel, de kleine testset en scorecode, simulatiedata van simpele objecten, het gefinetunede demomodel als de licentie van het basismodel dat toestaat. Dicht: een deel van de testantwoorden, de volledige trainingsdata van het verhuismodel, data van klantlijnen, bloemenskills en modellen op klantdata.
- **2026-12-18 · Open modellen worden nooit op klantdata getraind.**
- **2026-12-18 · Isaac Lab is de simulatieomgeving.**
- **2026-12-16 · Geen "mens helpt"-stap.** Bij een te lage kans geeft een feedbackmodel oorzaak en tip, eerst met vaste regels, maximaal drie rondes.
- **2026-12-12 · De text-to-grasp-demo vervangt de boeket-bureaudemo.**
- **2026-12-11 · Isaac Lab 2.3 op Isaac Sim 5.1.** Waarom: stabiel; Isaac Lab 3.0 was toen bèta. Zie "Open".
- **2026-12-11 · GPU met RT-cores** (L4, L40S, A10G, RTX). Waarom: Isaac Sim ondersteunt A100/H100 niet.

## Voorstel (nog niet besloten)

- Licenties: Apache 2.0 voor code en gewichten, CC BY 4.0 voor open data.
- De getallen en criteria in `docs/plan.md`.

## Open

- **Arm, gripper en camera's (vóór stap 1).** De handcamera moet van dichtbij scherp zien. De SO-101 was de keuze voor de bureaudemo.
- **Basismodel:** MolmoAct2 (voorkeur), π0.5 of Ash-Droid. Beslist vóór stap 2. Ash-Droid is commercieel gratis tot $20 miljoen jaaromzet; een grote integrator kan daarboven zitten. Het heeft een eigen licentie, dus Apache 2.0 kan daar waarschijnlijk niet zomaar; check vóór publicatie. De volledige licentietekst is nog niet gelezen.
- **Detectiemodel (vóór stap 3):** welk open model vindt onze objecten betrouwbaar.
- **Isaac Lab 2.3 of 3.x.** De main-branch van Isaac Lab staat op 3.1.0 (gezien 2026-12-20). De officiële agent-skills zijn voor 3.x geschreven. `envs/` is nog leeg, dus overstappen kost nu weinig. De sim-architect checkt of 3.x stabiel genoeg is.
- **Waar staat de code en hoe werken we samen in Git.**
- **Wie bouwt welk onderdeel, en wanneer moet de demo af zijn (vóór stap 1).**
- **Machineveiligheid (vóór stap 1):** welke wijzigingen in een werkcel vragen een nieuwe risicobeoordeling. Laten toetsen door een expert in machineveiligheid en CE-regels.
- **Bestaat er al een model dat voorspelt of een skill een verhuizing overleeft?** Een korte zoekronde vond niets; een grondige literatuurcheck moet dat bevestigen vóór de benchmark op de echte arm.
- **Wie bezit de data van partners, en mag Mushin erop trainen (vóór de eerste klantdata).** Data is pas een moat als Mushin die heeft én er volgens het contract op mag trainen.
- **Indeling van de repo:** de mappen komen uit de bureaudemo.

## Vervallen (bureaudemo, tot 2026-12-12)

Bewaard als geschiedenis. Niet meer op bouwen zonder nieuw besluit.

- 2026-12-11 · Drie taken in de demo (twee boeketrecepten en sorteren).
- 2026-12-11 · Eén teacher per taak.
- 2026-12-11 · Simdemo 15 januari, volledige demo 29 januari 2027.
- 2026-12-09 · Teacher met PPO via rsl_rl, student met DAgger, twijfeldetector met vijf action heads.
- 2026-12-09 · Taakspec met Qwen en een vast JSON-schema. Qwen is nog wel kandidaat voor "opdracht begrijpen".
- 2026-12-09 · Dashboard in Gradio.
- Open punt steelmodel (ketting van stukjes of stijf): geparkeerd tot stap 8.

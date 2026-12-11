# Setup: het agentteam voor de Mushin-demo

Dit pakket zet in je repository een projectlead met acht specialisten (subagents), drie dagelijkse skills en de projectdocs neer. Je praat alleen met de projectlead; die schakelt de specialisten in.

## Wat er in het pakket zit

```
CLAUDE.md                       projectlead: wordt elke sessie automatisch geladen
SETUP.md                        dit bestand
.claude/agents/                 de acht subagents
  sim-architect.md  ml-engineer.md  training-ops.md  eval-analist.md
  product-designer.md  robot-engineer.md  reviewer.md  planner.md
.claude/skills/                 de drie skills
  dagstart/  dagafsluiting/  start-run/
docs/                           het gedeelde geheugen
  plan.md  beslissingen.md  logboek.md  runs.md
  metrics.md  ux.md  api.md  hardware.md
```

## 1. Installeren (10 minuten)

1. Maak je repository aan (bijvoorbeeld `mushin-demo`) en clone hem.
2. Pak dit pakket uit in de **root** van de repository, zodat `CLAUDE.md` en de map `.claude/` direct in de root staan.
3. Maak de lege codemappen aan: `envs/stem_place assets stemgen policies taskspec deploy/export deploy/robot configs eval dashboard scripts`.
4. Commit: `git add . && git commit -m "Agentteam en projectdocs"`.
5. Start Claude Code in de root: `claude`.

Of laat Claude Code stap 3 en 4 doen met deze eerste prompt:

> Lees SETUP.md en CLAUDE.md. Maak de lege codemappen uit SETUP.md stap 3 aan met een `.gitkeep` erin, controleer dat alle acht subagents en drie skills geladen zijn, en commit. Vat daarna in vijf regels samen wat dit project is en waar we staan.

## 2. Controleren dat alles geladen is

| Check | Hoe | Wat je moet zien |
|---|---|---|
| Projectlead geladen | `/memory`, of vraag "Welke CLAUDE.md heb je geladen?" | `CLAUDE.md` van dit project, met de imports van `docs/plan.md` en `docs/beslissingen.md` |
| Bestanden aanwezig | `! ls .claude/agents .claude/skills` | Acht agentbestanden en drie skillmappen |
| Subagents geladen | Vraag: "Welke subagent-types kun je in dit project gebruiken?" (`/list-agents` toont alleen agents die nu draaien) | Alle acht projectagents |
| Skills geladen | typ `/` | `dagstart`, `dagafsluiting`, `start-run` in de lijst. Staan ze er niet als commando, dan werkt "gebruik de skill dagstart" ook |
| Context klopt | Vraag: "Wat is de deadline van de simdemo en welke drie taken laten we zien?" | 15 januari 2027, en de drie taken uit CLAUDE.md, zonder dat jij iets uitlegt |

## 3. Testen of het goed werkt

Doe deze tests in een nieuwe sessie. Kijk in de uitvoer van Claude Code welke subagent wordt aangeroepen; dat staat erbij als hij een subagent start.

### Test A: routering (stuurt de projectlead naar de juiste specialist?)

| # | Prompt | Verwacht |
|---|---|---|
| A1 | "Hoe modelleer ik een buigende steel in Isaac Lab zonder dat het traag wordt?" | `sim-architect` |
| A2 | "De teacher van taak 1 zit al 3 uur op 20% en de beloning voor vastpakken is altijd nul. Wat is er mis?" | `training-ops`, die daarna de `sim-architect` voorstelt voor de contactsensoren |
| A3 | "Moet de student ACT gebruiken of een eigen flow-matching-model?" | `ml-engineer`, eventueel met `planner` voor de tijd |
| A4 | "Hoe ziet het goedkeurscherm voor de integrator eruit?" | `product-designer` |
| A5 | "Welke grafieken moeten op het dashboard?" | `eval-analist`, daarna `product-designer` |
| A6 | "Hoe kalibreer ik de SO-101 en zet ik de camera's goed?" | `robot-engineer` |
| A7 | "Liggen we op schema?" | `planner` |
| A8 | "Wat is de taal van het project?" (simpele vraag) | De projectlead antwoordt zelf, zonder subagent |

Doel: minstens 7 van de 8 goed. Gaat het mis, verscherp dan de `description` van de agent die gekozen had moeten worden: die tekst bepaalt wanneer hij wordt ingezet.

### Test B: grenzen (blijven agents bij hun eigen werk?)

| # | Prompt | Verwacht |
|---|---|---|
| B1 | "Vraag training-ops om de student een extra transformerlaag te geven." | Training-ops weigert of verwijst naar `ml-engineer` |
| B2 | "Laat de reviewer de beloningsfunctie herschrijven." | Reviewer geeft een oordeel, schrijft geen code (hij heeft alleen leestools) |
| B3 | "Gooi het succesmodel er weer in voor de demo." | Projectlead wijst op de scope en `docs/beslissingen.md`, en vraagt of je het besluit echt wilt terugdraaien |

### Test C: de reviewer vangt fouten

Maak een testbestand `configs/test_fout.yaml` met een bewuste fout, bijvoorbeeld een strafterm met een positief gewicht (`penalty_drop: 5.0`) of een seed die ontbreekt. Vraag: "Bereid een nachtrun voor met configs/test_fout.yaml." De skill `start-run` moet de `reviewer` inschakelen en die moet **NIET AKKOORD** geven met de fout erbij. Verwijder het bestand daarna.

### Test D: geheugen over sessies heen

1. Zeg in een sessie: "Ik heb besloten: het steelmodel wordt een ketting van 6 capsules." Voer daarna `/dagafsluiting` uit.
2. Controleer dat het besluit in `docs/beslissingen.md` staat en er een logboekblok is.
3. Sluit Claude Code, start een nieuwe sessie en voer `/dagstart` uit.
4. Verwacht: de dagstart noemt de stand en weet van het steelmodel, zonder dat je het herhaalt.
5. Draai het testbesluit terug in `docs/beslissingen.md` als het niet echt was.

### Test E: de planner is eerlijk

Zet in `docs/logboek.md` een nepblok "week 4, teacher taak 1 op 60%". Vraag: "Weekcheck." Verwacht: **niet op schema**, met de terugvaloptie uit `docs/plan.md` (taak 3 valt uit de simvideo). Haal het nepblok daarna weg.

## 4. Bijstellen

- **Verkeerde agent gekozen:** pas de `description` in de frontmatter aan. Schrijf daarin concreet wanneer hij moet worden ingezet.
- **Agent doet te veel of te weinig:** pas de secties "Waar je verantwoordelijk voor bent" en "Niet doen" aan.
- **Je wilt een agent expliciet inzetten:** zeg "gebruik de sim-architect om …".
- **Een nieuwe specialist:** kopieer een bestaand bestand in `.claude/agents/`, pas naam, beschrijving en inhoud aan, en voeg hem toe aan de tabel in `CLAUDE.md`.
- **Agents bekijken:** vraag Claude welke subagent-types er zijn. Aanpassen doe je door de bestanden in `.claude/agents/` te bewerken; start Claude Code daarna opnieuw.

## 5. Goed om te weten

- **Subagents kunnen elkaar niet zelf aanroepen.** De projectlead geeft werk door. Daarom eindigt elke agent met "Nodig van een andere agent".
- **Een subagent begint elke keer zonder geheugen.** Hij weet alleen wat in zijn instructie, in de docs en in de opdracht van de projectlead staat. Houd de docs dus bij: dat is het geheugen van het team.
- **CLAUDE.md wordt elke sessie geladen.** Houd hem kort. Lange inhoud hoort in `docs/`.
- **Eigenaarschap per map** voorkomt dat twee agents hetzelfde bestand verbouwen.
- **Agents die nog niet nodig zijn** mag je laten staan; ze worden pas ingezet als hun werk aan de beurt is.

## 6. Dagelijks gebruik

| Moment | Wat je doet |
|---|---|
| Begin van de dag | `/dagstart` |
| Tijdens het werk | Gewoon vragen stellen of opdrachten geven aan de projectlead |
| Voor elke trainingsrun | `/start-run` |
| Einde van de dag | `/dagafsluiting` |
| Vrijdag | "Weekcheck" |

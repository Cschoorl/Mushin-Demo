---
name: dagstart
description: Start van een werkdag aan de Mushin-demo. Leest logboek, laatste runs en planning, en geeft een korte dagplanning. Gebruik als Caesar begint te werken of vraagt wat hij vandaag moet doen.
---

# Dagstart

1. Lees het blok "Huidige stand" in `CLAUDE.md`.
2. Lees de bovenste twee blokken van `docs/logboek.md`, vooral "Morgen eerst".
3. Lees de bovenste regels van `docs/runs.md`. Is er een nachtrun gedraaid, vraag dan de `eval-analist` om de score op de testset en de top drie oorzaken van mislukkingen.
4. Zoek in `docs/plan.md` de huidige week en het "klaar als".
5. Geef Caesar dit terug, kort:
   - **Stand:** week N, dag X van Y werkdagen deze week, op schema ja/nee.
   - **Nachtrun:** score en wat opvalt (of "geen run").
   - **Vandaag:** maximaal drie taken, in volgorde, elk met de subagent die het oppakt.
   - **Let op:** één risico of open beslissing, als die er is.

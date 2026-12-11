---
name: start-run
description: Bereidt een trainingsrun voor, laat hem nakijken en start hem pas na akkoord. Gebruik altijd voordat een trainingsrun of nachtrun op de GPU-machine wordt gestart.
---

# Start een run

1. **Voorstel.** Vraag `training-ops` om het voorstel: taak, run-naam, config in `configs/`, wat er anders is dan de vorige run en waarom, en wat het verwachte effect is.
2. **Review.** Geef het voorstel en de betrokken bestanden (config, beloning, trainingsscript) aan de `reviewer`.
3. **Oordeel.**
   - NIET AKKOORD: laat `training-ops` (of de eigenaar van het bestand) de punten oplossen en ga terug naar stap 2.
   - AKKOORD of AKKOORD MET OPMERKINGEN: ga door; zet de opmerkingen in het antwoord aan Caesar.
4. **Controle vooraf.** Check dat de config gecommit is, checkpoints naar blijvende opslag gaan en logging aan staat.
5. **Bevestiging.** Laat Caesar het commando zien en vraag om een ja voordat je start.
6. **Starten.** Start de run (in tmux of als achtergrondproces op de GPU-machine) en noteer hoe je de logs kunt volgen.
7. **Vastleggen.** Voeg een regel toe aan `docs/runs.md` met datum, naam, taak, config, wat veranderd is en "reviewer akkoord". Score en conclusie vult `training-ops` in na de run.

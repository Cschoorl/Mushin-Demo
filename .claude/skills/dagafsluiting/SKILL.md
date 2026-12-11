---
name: dagafsluiting
description: Einde van een werkdag aan de Mushin-demo. Werkt het logboek, de beslissingen en de huidige stand bij. Gebruik als Caesar stopt met werken of vraagt om de dag af te sluiten.
---

# Dagafsluiting

1. Vat samen wat er vandaag in dit gesprek en in git is gebeurd (`git log --since=midnight --oneline`).
2. Vraag Caesar in één bericht om aan te vullen of te corrigeren: waar liep je op vast, wat moet morgen eerst? Wacht op zijn antwoord.
3. Schrijf bovenaan `docs/logboek.md` een nieuw blok volgens het sjabloon in dat bestand.
4. Zijn er vandaag beslissingen genomen, zet ze bovenaan onder "Genomen" in `docs/beslissingen.md` (datum · besluit · waarom · alternatief). Haal opgeloste punten weg uit "Open".
5. Werk het blok "Huidige stand" in `CLAUDE.md` bij: week, volgende mijlpaal.
6. Start er een nachtrun, verwijs dan naar `/start-run`; start zelf niets.
7. Commit de gewijzigde docs met de boodschap `docs: dagafsluiting JJJJ-MM-DD`.

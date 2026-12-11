# Plan bureaudemo

Simdemo af op 15 januari 2027, volledige demo op de SO-101 op 29 januari 2027. Elke week is pas af als het "klaar als" gehaald is.

| Week | Data | Doel | Klaar als |
|---|---|---|---|
| 0 | t/m 13 dec | Opzet | GPU-machine met RT-kaart bereikbaar, repo met deze structuur, accounts klaar, SO-101 besteld |
| 1 | 14–18 dec | Isaac Lab, SO-101 in sim, steeltest | Arm beweegt correct in sim; besluit steelmodel staat in beslissingen.md |
| 2 | 21–24 dec | Scène, stelengenerator, variaties, bak voor taak 3 | 16 omgevingen zichtbaar verschillend, camera's geven beeld, sim niet merkbaar trager |
| 3 | 28 dec–1 jan | Taakspec (3 taken), beloning, teacher taak 1 | 20 testzinnen geven geldige taakspec; teacher taak 1 >70% met lopende band; test C herhaald met een kopie van de echte config van taak 1 met `penalty_drop` positief, reviewer geeft NIET AKKOORD op alleen die fout |
| 4 | 4–8 jan | Teacher taak 1 naar 95%, teachers taak 2 en 3 starten, testsets, dashboard | Taak 1 95% op testset, taak 2 en 3 >80%, goedkeuren in dashboard werkt |
| 5 | 11–15 jan | Taak 2 en 3 naar 95%, hele flow, simvideo | Alle drie 95%; video van 90–120 s; tag `v0.1-sim` |
| 6 | 18–22 jan | Student (3 taken) met DAgger, twijfeldetector, export, arm klaarzetten | Student dicht bij teachers op alle testsets; stap < 33 ms; arm gekalibreerd |
| 7 | 25–29 jan | Echte arm, testrondes, release | Eindmeting taak 1 (100 pogingen), taak 2 en 3 (elk 30), video, release online |

## Testrondes week 7

| Dag | Test | Pogingen |
|---|---|---|
| 1 | Rooktest met model | 10 |
| 1 | Nulmeting | 50 |
| 2 | Bijtrainen, daarna ronde 2 | 50 |
| 3 | Eindmeting taak 1, daarna taak 2 en 3, video | 100 + 2 × 30 |

## Terugvalopties

- Steeltest no-go → stijvere stelen (één lichaam of twee stukken).
- Taak 1 op 8 januari niet op 95% → taak 3 valt uit de simvideo.
- Student met eigen flow-matching-model te traag te bouwen → ACT of Diffusion Policy uit LeRobot.
- Flow matching te traag op de laptop → minder rekenstappen of kleinere transformer.

## Volledige handleiding

De uitgebreide stappen per week staan in de Claude Doc "Mushin bureaudemo: bouwhandleiding". Dit bestand is de korte versie voor de agents.

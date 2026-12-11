# API tussen dashboard en back-end

Eigenaar: product-designer. Anderen bouwen ertegen, maar veranderen dit contract niet zelf.

| Actie | Aanroep | Invoer | Uitvoer | Bouwt aan de back-end |
|---|---|---|---|---|
| Taak omzetten | `make_taskspec` | tekst | taakspec (JSON) of foutmelding | ml-engineer |
| Run starten | `start_run` | taakspec, config | run-naam | training-ops |
| Resultaten ophalen | `get_results` | run-naam | score, video-paden, metrics | eval-analist |
| Goedkeuren | `approve` | run-naam, ja/nee, reden | bevestiging | product-designer |

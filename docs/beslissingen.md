# Beslissingen

Elke keuze met gevolgen. Nieuwste bovenaan. Formaat: datum · besluit · waarom · alternatief.

## Genomen

- **2026-12-11 · Steelmodel: ketting van 6 capsules (TESTBESLUIT, test D uit `SETUP.md`).** Door Caesar ingevoerd als test van het geheugen over sessies heen; terugdraaien na de test, dan gaat het steelmodel terug naar "Open" tot na de steeltest in week 1. Waarom: test, geen inhoudelijke reden. Alternatief: stijve steel (één lichaam of twee stukken), ook de terugvaloptie bij no-go.
- **2026-12-11 · Drie taken in de demo, optie B.** Twee recepten opleggen en sorteren, alle drie al in de simdemo van 15 januari. Waarom: laat zien dat het text to skill is, niet één truc. Kost: januari 4 dagen per week, bijna geen buffer. Alternatief: taak 3 pas in week 6.
- **2026-12-11 · Eén teacher per taak.** Waarom: simpeler en veiliger voor de deadline. Alternatief: één multi-task teacher met de taakspec als invoer, na de demo.
- **2026-12-11 · Succesmodel en afstandsmeter van de twijfeldetector naar de MVP.** Waarom: in simulatie is de uitkomst bekend; vijf action heads volstaan voor de demo.
- **2026-12-11 · Isaac Lab 2.3 op Isaac Sim 5.1.** Waarom: stabiel; Isaac Lab 3.0 is nog bèta.
- **2026-12-11 · GPU met RT-cores** (L4, L40S, A10G, RTX). Waarom: Isaac Sim ondersteunt A100/H100 niet.
- **2026-12-11 · Simdemo 15 januari, volledige demo 29 januari 2027.**
- **2026-12-09 · Teacher:** PPO via rsl_rl, MLP 512-256-128, volledige sim-informatie, 95% als doel.
- **2026-12-09 · Student:** camerabeeld (pols + boven, ~224 px), gewrichten, bandsnelheid, taakcode → doelhoeken + grijper, ~30 Hz. Getraind met DAgger op de teachers.
- **2026-12-09 · Twijfeldetector:** vijf action heads op de student; onenigheid = twijfel.
- **2026-12-09 · Taakspec:** Qwen met een vast JSON-schema en voorbeelden.
- **2026-12-09 · Dashboard:** eenvoudige webapp (Gradio): taak, taakspec, video's, score, goedkeuren.
- **2026-12-09 · Open code:** GitHub onder Apache 2.0, data en modellen op Hugging Face in LeRobot-formaat. Dicht: alle klantdata, modellen op lijndata, dashboard, Mushin Edge.

## Open

- **Student:** bestaand model (ACT of Diffusion Policy uit LeRobot) of eigen model met flow matching. Beslissen vóór maandag 18 januari.
- **Alleen of met iemand erbij bouwen.**

## Na de demo

- Multi-task teacher.
- Succesmodel en afstandsmeter.
- Stelen uit een bos halen, meerdere recepten op een echte lijn, world model.

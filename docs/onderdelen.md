# Onderdelen: input, output en klaar-als

Overgenomen uit het scope-document (archief, https://claude.ai/artifact/Cmea6mUwdmfdbvYUfNHQUG) en gelijk aan het systeemontwerp in het werkpaper. Bij verschil geldt het werkpaper. Verander de input of output van een onderdeel alleen in overleg, want andere onderdelen leunen erop. Alles hoort bij fase 1, behalve het verhuismodel.

De twee flowtekeningen staan alleen in het werkpaper: de Mushin-flow (van opdracht tot greep, en de check vóór een verhuizing) en de flow van het verhuismodel (deel 1 trainen, deel 2 gebruiken).

## Opdracht begrijpen
- **Input:** spraak of getypte tekst
- **Wie doet het:** Whisper voor spraak en Qwen voor de taak, allebei nog kandidaat
- **Output:** taak en doelobject
- **Bouw dit:** spraak naar tekst, daarna een vast opdrachtformaat met actie, object en kenmerken
- **Klaar als:** dezelfde opdracht steeds hetzelfde doelobject geeft en bij twijfel een vraag volgt

## Object vinden
- **Input:** doelobject en overzichtsbeeld
- **Wie doet het:** een open detectiemodel, nog te kiezen
- **Output:** plek van het object
- **Bouw dit:** detectie in het overzichtsbeeld, met plek en zekerheid
- **Klaar als:** het juiste object wordt gevonden tussen andere objecten en "niet gevonden" de flow stopt

## Kompas
- **Input:** plek van het object, markers en beide camera's
- **Wie doet het:** AprilTags en rekenregels, geen AI
- **Output:** richting, afstand en hoek tot de hand
- **Bouw dit:** kalibratie van beide camera's, markers en de omrekening naar de hand
- **Klaar als:** de robot nog goed pakt nadat de overzichtscamera 10 cm is verschoven

## Bewegingsmodel
- **Input:** taak, kompas en beide camerabeelden
- **Wie doet het:** MolmoAct2 (voorkeur), π0.5 of Ash-Droid, door ons gefinetuned
- **Output:** meerdere greepvoorstellen
- **Bouw dit:** één interface voor alle drie de modellen, zodat wisselen kan
- **Klaar als:** het model per opdracht meerdere, echt verschillende grepen geeft

## Greepscore
- **Input:** greepvoorstellen en camerabeeld
- **Wie doet het:** een eigen klein model
- **Output:** kans op succes per greep
- **Bouw dit:** eerst een simpele score, later getraind op het logboek
- **Klaar als:** een hogere score in echte tests vaker succes betekent

## Feedbackmodel
- **Input:** afgekeurde grepen, scores en camerabeeld
- **Wie doet het:** een eigen klein model, eerst met vaste regels
- **Output:** oorzaak en tip, zoals een andere hoek of opnieuw kijken
- **Bouw dit:** vaste regels met maximaal drie rondes, daarna veilig stoppen
- **Klaar als:** het wint van drie keer willekeurig een nieuwe greep vragen

Het feedbackmodel zegt waarom een greep slecht scoort en wat er anders moet, vóórdat de arm grijpt. Het kiest uit een vaste lijst; de demo begint met vaste regels, zonder training.

- **Object slecht zichtbaar:** handcamera verplaatsen en opnieuw kijken
- **Ander object in de weg:** andere kant of hoek
- **Te dicht bij de rand of bloemkop:** grijppunt verschuiven
- **Arm kan er slecht bij:** andere beginstand

Test: vergelijk het feedbackmodel met drie keer willekeurig een nieuw greepvoorstel vragen. Meet hoe vaak de robot echt goed pakt, niet alleen of de score stijgt. Wint het feedbackmodel niet, dan laten we het weg.

## Veiligheidslimieten
- **Input:** gekozen greep
- **Wie doet het:** vaste regels, geen AI
- **Output:** toegestane beweging of stop
- **Bouw dit:** een aparte laag tussen model en arm voor werkgebied, snelheid, kracht en noodstop
- **Klaar als:** een overschrijding altijd wordt geblokkeerd, wat het model ook vraagt

## Robotarm en gripper
- **Input:** toegestane beweging
- **Wie doet het:** robotbesturing, met motorstroom als tastzin
- **Output:** greep en meetwaarden
- **Bouw dit:** aansturing, motorstroom uitlezen en een testlift van 1 cm
- **Klaar als:** wegglijden wordt herkend en tot een andere greep leidt

## Logboek
- **Input:** beelden, keuzes en resultaat
- **Wie doet het:** opslag, geen AI
- **Output:** trainingsdata
- **Bouw dit:** één vast dataformaat voor elke poging
- **Klaar als:** elke poging achteraf volledig terug te kijken is

Wat elke poging logt:

- **Input:** opdracht, beelden van beide camera's en plek van het object
- **Keuzes:** alle grepen met hun score, feedback per ronde en de gekozen beweging
- **Resultaat:** motorstroom, gelukt of mislukt, en de oorzaak als die bekend is
- **Versies:** welk model, welke instellingen en welke kalibratie zijn gebruikt

## Verhuismodel (fase 2)
- **Input:** de skill en wat er verandert, zoals camera, licht, object of gripper
- **Wie doet het:** een eigen model, open weight
- **Output:** kans op succes, waarschijnlijkste faaloorzaak en het aantal echte tests dat nog nodig is
- **Bouw dit:** het model plus simpele baselines om mee te vergelijken
- **Klaar als:** het wint van de baselines op werkcellen die het nooit zag

Het verhuismodel beantwoordt één vraag: deze skill werkte in werkcel A, werkt hij ook in B? Het is geen worldmodel: het voorspelt een score, niet hoe de hele scène beweegt. Open weight betekent dat anderen het getrainde model kunnen gebruiken, maar niet alle trainingsdata krijgen.

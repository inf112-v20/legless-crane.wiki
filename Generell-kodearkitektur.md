Tanken er at vi kommer til å ha én UML versjon for slik prosjektet er planlagt. Samtidig kommer vi til å ha en UML hentet ut fra Eclipse/IntelliJ for hvordan koden fungerer mot slutten av hver sprint på 2-3 uker.

Den foreløpige arkitekturen på koden vår er strukturert slik at vi har "rendering" separert fra forretningslogikken vår slik at det lettere er mulig å endre på en av disse komponentene uten å påvirke hverandre.

Første iterasjon av Renderer følger bruksanvisningen som ble gjort tilgjengelig i mitt.uib. Det er noe forskjell her, det eneste nevneverdige er at vi ikke bruker de teksturene for spillerbrikken som er i mitt.uib. Dette hang litt igjen fra tidligere eksperimentering med å få brett osv. på plass på skjermen før bruksanvisningen ble tilgjengelig.

Mainmetoden vår kaller Renderer() og for øyeblikket er det ikke noe samspill mellom Renderer() og planlagt forretningslogikk til spillet. 

Vi har kopiert over heltallslistene som brukes for hvert lag i Board1.tmx filen vår som da representerer hvert lag og en ID til hver type brikke som er plassert i det laget. Dette ligger lagret i BoardAndLayers objektet vårt som da kan initialiseres enten med en todimensjonal int array som argument, eller uten noen argumenter for å få standardbrettet vi har laget i Tiled og kopiert over lagene til.

Grunnen til at vi tillater begge deler er så vi lett kan teste med forskjellige brett enn det som vi har hardkodet inn. For øyeblikket så leses BoardAndLayers objektet med brett inn lag for lag i Board klassen vår. Vi lagrer for øyeblikket hver rute i brettet som en Tile enum, dette er en midlertidig løsning så vi kommer i gang. Det skal senere byttes ut med egne Tile objekter som lagrer egne egenskaper som canBlockMovement(), killsPlayer(), movesPlayer(), rotatesPlayer() og sikkert andre egenskaper vi kan tenke på etterhvert.

Vi har en kjent problematikk når vi leser inn flere lag i én ny liste, dette kan selvsagt skape konflikter om det er mer enn ett element på et rute. Dette er litt avhengig av brettet som lages da det er stort sett vegger og lasere som overlapper andre elementer på brettet. Dette er noe vi kommer til å se på igjen når vi får inn Tile objekter, her kan et generelt objekt gjerne få så mange egenskaper vi ønsker, og om vi da legger til disse egenskapene etterhvert som vi leser inn lag av brettet bør det være problemfritt.

Vi hadde håpet å få på plass en første versjon av Game klassen vår som skulle drive gameloopen, det ville da tatt i bruk Board klassen for å lese inn brett og hvis nødvendig endre det. Så for øyeblikket er Board klassen kun noe som brukes av testene vi får på plass før slutten av denne sprinten.







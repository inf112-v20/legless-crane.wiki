# Kravspesifikasjoner
Vil bli oppdatert fortløpende. 

- Man programmerer en robot som beveger seg på et kart ved hjelp av kort (moves) som tilsvarer enkle bevegelser
- Man vinner ved å besøke alle flaggende i stigende rekkefølge
- Man har tre liv, mister man alle er man ute av spillet
- Den som først kommer seg innom alle flaggene (på gyldig måte) vinner
- Vil man spille til alle kommer i mål eller dør? (tvilsomt?)
 Eller avsluttes spillet når første spiller kommer i mål?
- Gameloop er rundebasert, hver runde består av 5 faser.
  ###### 0: Roboter som skal i powerdown settes i powerdown
  ###### 1: Kort deles ut
  ###### 2: Alle programmerer robotens fem faser (1 programkort pr fase). Spillere godkjenner sine kort og kan deretter ikke endre dem (de er da overført til roboten). Når nest siste spiller har godkjent sine kort, får sistemann 30 sekunder til å legge ned sine kort. Gjenværende registre fylles med random kort fra hånden til spilleren.
  ###### 3: Spillrunden gjennomføres med fem faser
     I hver fase utføres robotens program for den fasen, elementer på brettet beveger seg, og lasere skyter, skade deles 
     ut
  4: Opprydning: eventuelle optionskort deles ut, skade fjernes og roboter i powerdown vekkes til live igjen, roboter som 
     gjenoppstår fra de døde settes ut på brettet igjen

## MVP
- Ha et spillebrett
- Vvise en brikke
- Kunne flytte en brikke
- Spille fra ulike maskiner
- Dele ut kort
- Velge kort (5 av 9)
- Flytte brikke utfra kort
- Dele ut nye kort ved ny runde
- Vise flere (i alle fall to) brikker på samme brett
- Dele ut kort til hver robot
- Flytte flere brikker samtidig
- Flytte brikker utfra prioritet på kort
- Sortere fase sine bevegelseskort
- Flagg på brettet
- Kunne registrere at en robot har vært innom et flagg
- Håndtere konflikter i bevegelse riktig
- Kunne legge igjen backup
- Restarte fra backup v ødeleggelse
- Går du i et hull, blir du ødelagt, mister et liv og begynner fra forrige backup
- Går du av brettet, blir du ødelagt, mister et liv og begynner fra forrige backup
- Blir du skutt i fillebiter (9 i skade) blir du ødelagt, mister et liv og begynner fra forrige backup
- Vender en robot mot deg ved slutten av en fase blir du skutt og får en i skade
- Får du skade får du mindre kort i henhold til skaden du har
- Kan ikke gå gjennom vegger
- For mye skade brenner fast programkort fra runde til runde


## Nice to have

- Kunne ta powerdown for å reparere skade
- Options-kort, som endrer reglene for deg (bad stuff for andre, good stuff for deg osv)
- Pushers, teleportere og andre elementer på brettet
- Kunne lage større brett/sette sammen ulike brett
- Andre elementer på brettet
- Generere hvordan brett kobles sammen?
- Generere brett?
- Vanskelighetsgrad på brett??
- Single player
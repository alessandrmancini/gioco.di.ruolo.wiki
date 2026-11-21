# Come eseguire i test
Dalla cartella principale del progetto: 
```bash
./gradlew test #mac
./gradlew.bat test #windows
```
Tutte le classi di test si trovano in: `src/test/java/it/unicam/cs/mpgc/rpg125715`

---

Sotto elencate classi di test e cosa verificano:

- **BattleServiceTest**: vincitore, pareggio (vince chi difende), perdite, bonus dei leader (Attila, Federico), bonus delle città e delle unità d'assedio, moltiplicatore del dado
- **MovementServiceTest**: spostamento su un nodo adiacente, mosse non valide, divieto di attacco nel primo turno, battaglia, ritirata, conquista di una città, annullamento della mossa
- **ConquestServiceTest**: conquista di una città, nuova capitale, giocatore sconfitto, abbandono per ribellione, fondazione di una città da parte di chi non ne ha più
- **RecruitmentServiceTest**: costo delle unità (sconti di città e specializzazione, malus di Cesare, costo minimo), unità reclutabili per livello di città, elefanti di Annibale, controlli prima di pagare
- **ArmyServiceTest**: costo crescente dei nuovi eserciti, creazione in una città propria, distruzione, ricomparsa in capitale
- **RibellioneServiceTest**: probabilità di ribellione e sue cause, effetto di Giovanna d'Arco, ribellione sedata da un presidio, città persa dopo troppi turni
- **PunteggioServiceTest**: punti per capitali e livelli delle città, penalità per le ribellioni, battaglie vinte, bonus più oro e più città, ordine della classifica
- **SerializzazionePartitaRepositoryTest**: salvataggio e caricamento di una partita, collegamenti tra oggetti dopo il caricamento, file non validi o di un'altra versione
- **DiceServiceTest**: moltiplicatori del dado per i leader normali, per Giulio Cesare e per Qin Shi Huang
- **TurnServiceTest**: passaggio del turno al giocatore successivo, partita non iniziata o già finita, fine partita con un solo giocatore rimasto

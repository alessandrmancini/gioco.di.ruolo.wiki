Tutto il codice si trova nel modulo `it.unicam.cs.mpgc.rpg125715`, è organizzato in 4 strati:

- Vista (JavaFX) --> RpgApplication · GameController · MapView · game-view.fxml · game.css
- Servizi (regole) --> TurnService · MovementService · BattleService · ...        
- Modello (stato) --> Game · Player · Territory · City · Location · Army · Unit        
- Persistenza --> PartitaRepository · SerializzazionePartitaRepository · MapDefinition

Il modello contiene solo lo stato e controlla la validità dei dati: gli argomenti nulli o non validi provocano `IllegalArgumentException`.
Le regole stanno tutte nei servizi. La vista non contiene logica di gioco: chiama i servizi e mostra il risultato o il messaggio dell'eccezione

# Diagramma delle classi
```mermaid
classDiagram
    Game "1" --> "*" Player
    Game "1" --> "*" Location
    Game --> VictoryMode
    Player "1" --> "1" Territory
    Player "1" --> "*" Army
    Player --> LeaderType
    Player --> PlayerKind
    Territory "1" --> "*" City
    Territory --> City : capitale
    City --> CityLevel
    City --> CitySpecialization
    City --> "0..1" Ribellione
    City --> Location
    Location --> "*" Location : adiacenti
    Location --> "0..2" Army
    Army "1" --> "*" Unit
    Unit --> UnitType
```

# Modello

|Classe | Responsabilità|
|---|---|
|Game| Stato della partita: giocatori, nodi della mappa, giocatore di turno, round, modalità, eventi da mostrare nel log, partita finita|
|Player | Giocatore umano o bot: leder, oro, territorio, eserciti, battaglie vinte, nemici dichiarati(solo per i bot)|
|Territory | Insieme delle città di un giocatore e scelta della capitale|
|City | Città: livello, specializzazione, proprietario, eventuale ribellione, ex proprietario|
|Location | Nodo della mappa: coordinate, nodi adiacenti, città (facoltativa), al massimo 2 eserciti|
|Army | Esercito: proprietario, posizione, unità, se può ancora muovere|
|Unit| Unità: tipo, attacco, difesa, costo|
|Ribellione| Conta i turni di ribellione di una città|
|BattleResult| Risultato di una battaglia: tiri, totali, perdite, vincitore|
|Enum| LeaderType, CityType, CityLevel, CitySpecialization, UnitType, PlayerKind, VictoryMode, EntityType|

# Servizi

| Classe | Responsabilità|
|---|---|
|GameInitializationService|Crea una nuova partita: giocatori, mappa, eserciti iniziali, nemici dei bot|
|GameSetUpService|Crea giocatori, territori, città e nodi con id univoci|
|MapSetUpService|Costruisce i nodi e i collegamenti a partire da `MapDefinition` e vi colloca le città|
|TurnService|Passaggio del turno: sblocco eserciti, ribellioni, oro, limite di round|
|MovementService|Movimento degli eserciti, battaglia, ritirata, conquista, annullamento dell'ultimo spostamento|
|BattleService|Calcolo della battaglia: bonus, dadi, perdite|
|DiceService(DiceRoller)|Tiro del dado con le tabelle dei leader|
|ConquestService|Passaggio di una città a un altro giocatore, abbandono per ribellione, fondazione di una città|
|ConstructionService|Miglioramento e specializzazione delle città|
|RecruitmentService|Reclutamento delle unità e calcolo dei costi|
|ArmyService|Creazione e distruzione degli eserciti|
|RibellioneService|Probabilità, avvio e risoluzione delle ribellioni|
|PunteggioService|Punti e classifica della modalità a punti|
|EsitoPartitaService|Quando finisce la partita e chi ha vinto|
|IdGenerator|Id univoci per tipo di entità; dopo un caricamento si riallinea agli id già presenti|
|UnitFactory|Creazione delle unità con le statistiche del leader|
|GameInfo, Tutorial|Testi della legenda, dei leader e del tutorial|
|BotTurnService,BotDecisionService, NemiciService, StrategiaLeader, LeaderStrategy, StratgiaBase, Strategia*|Intelligenza dei bot|

# Vista e controller

|File|Ruolo|
|---|---|
|Launcher|main: avvia l'applicazione|
|RpgApplication|Carica `game-view.fxml` e `game.css` e apre la finestra|
|game-view.fxml|Layout: barra in alto, mappa al centro, pannello laterale, log in basso, schermata di nuova partita sovrapposta|
|GameController|Controller FXML della schermata di gioco: riceve i click, chiama i servizi e aggiorna pulsanti e etichette|
|ServiziPartita|Crea e collega tutti i servizi. Se ne crea uno nuovo per ogni partita|
|ImpostazionePartitaView|Schermata "Nuova partita": numero di umani, leader di ciascuno, modalità di vittoria|
|EsecutoreTurniBot|Fa giocare i bot un'azione alla volta, con pausa e animazione; avvisa il controller tramite l'interfaccia `Ascoltatore`|
|GestoreSalvataggi|Finestra di scelta del file e chiamata al `PartitaRepository` per salvare o caricare|
|PannelloGiocatori| Elenco dei giocatori nel pannello laterale|
|RegistroPartita| Log testuale della partita (messaggi, eventi, inizio di ogni round)|
|Dialoghi|Finestre secondarie: tutorial, legenda, fine partita, giocatore eliminato|
|ConvertitoriTesto|Come mostrare leader, modalità ed enum nelle ComboBox|
|MapView|Disegna la mappa: sfondo, regioni colorate per proprietario (l'immagine viene ricalcolata solo quando una città cambia proprietario), nodi, collegamenti, città ed eserciti; zoom, evidenziazione delle mosse possibili e animazione degli spostamenti|

# Risorse
(in src/main/resources/...)
- `mappa.txt`: grafo della mappa
- `mappa_bianco_nero.png`: sfondo
- `regioni_id.png`: in ogni pixel il canale rosso contiene il numero della città a cui appartiene; serve per colorare le regioni
- `leaders*.png`: ritratti dei leader

# Documentazione del codice
Le classi e i metodi principali sono commentati in Javadoc e si leggono direttamente nell'IDE.
La documentazione HTML si genera con: 
```bash
./gradlew javadoc      # risultato in build/docs/javadoc/index.html
```
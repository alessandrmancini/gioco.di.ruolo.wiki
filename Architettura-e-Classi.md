Tutto il codice si trova nel modulo `it.unica.cs.mpgc.rpg125715`, è organizzato in 4 strati:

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



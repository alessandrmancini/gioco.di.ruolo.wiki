Le fazioni non scelte dai giocatori umani sono controllate dai bot. Tutti i bot usano lo stesso metodo di decisione (`BotDecisionService`), ma ogni leader ha una strategia che ne cambia il comportamento (`LeaderStrategy`).

# Struttura
```mermaid
classDiagram
    GameController --> BotTurnService
    BotTurnService --> BotDecisionService
    BotDecisionService --> StrategiaLeader
    BotDecisionService --> NemiciService
    StrategiaLeader --> "8" LeaderStrategy
    LeaderStrategy <|.. StrategiaBase
    StrategiaBase <|-- StrategiaLeader
    BotDecisionService ..> BotDecision : crea
```
(`StrategiaLeader` sta per tutte le 8 strategie: Giulio Cesare, Giovanna d'Arco, Attile, ...)

|Classe|Ruolo|
|---|---|
|BotTurnService|Esegue il turno di un bot ,un'azione alla volta, così alla vista può mostrarle con una pausa e un'animazione. Massimo 5 azioni per turno|
|BotDecisionService|Sceglie l'azione successiva e restutuisce una `BotDecision`|
|NemiciService|Assegtna i nemici a inizio partita e calcola le distanze sulla mappa|
|LeaderStrategy|Interfaccia con i punti principali del comportamento|
|StrategiaBase|Classe astratta con i calcoli comuni (forza di un esercito, margine di attacco, città di confine,...|
|StrategiaLeader|Registo che associa a ogni `LeaderType` la sua strategia|

# Nemici dichiarati
A inizio partita ogni bor riceve 2 nemici, scelti tra i giocatori più vicini sulla mappa. Le distanze tra due giocatori è quella minima tra due delle loro città.

Per evitare che tutti i bot inseguano lo stesso giocatore, uno stesso giocatore viene scelto come nemico al massimo da 2 bot, finchè ci sono alternative. I bot scelgono in ordine casuale.

# Come decide un bot
A ogni azione `BotDecisionService.decide()` controlla, in ques'ordine:
1. Priorità assolute:
  - difendere la capitale se è minacciata
  - difendere le città con un nemico vicino
  - sedare le ribellioni
2. Priorità del leader:
  - contrattacco (Federico Barbarossa)
  - ritorno della guardia in capitale (Giulio Cesare)
  - specializzazioni da fare subito
3. Scelta pesata: altrimenti raccoglie le azioni possibili e ne estrae una a caso, con probabilità proporzionale al peso che il leader da a ciascuna
|Indice|Azione|
|---|---|
|0|Migliorare una città (peso doppio finchè non ha nessuna Città o Metropoli)|
|1|Specializzare una città|
|2|Reclutare|
|3| Creare un esercito|
|4|Attaccare|
|5| Muovere|
| - |Passare (peso fisso a 1)|

Quando ha nemici ancora in gioco, il bot li insegue.
Attacco e movimento diventano un'unica azione che avvicina un esercito ai nemici, attaccando lungo la strada se conviene; il peso è attacco + movimento + `bonusCaccia()`.

## Strategie dei leader
|Leader|Pesi[costr, spec, recl, eserc, att, mov]| Comportamento |
|---|---|---|
|Qin Shi Huang|5,3,4,3,3,3|Prudente: attacca solo con almeno il doppio dell'attacco rispetto alla difesa nemica; evita i nodi vicini a molti nemici; specializza prima in commerciale e agricola|
|Attila|1,1,3,3,7,4|Aggressivo: preferisce bersagli poco difesi; si muove vicino ai propri eserciti; se un nemico ha città sviluppate reclama prima le macchine d'assedio|
|Regina Elisabetta|4,4,3,2,2,2|Economica: attacca solo con un margine di almeno 5; specializza in commerciale e agricola|
|Alessandro Magno|2,2,3,4,6,4|Espansione: con più eserciti attacca solo se almeno due possono raggiungere il bersaglio; preferisce le città nemiche; prima specializzazione in una città di frontiera|
|Annibale|2,3,4,3,5,3|Attacca solo con l'esercito più forte (prima per numero di elefanti); preferisce i nodi meno collegati; specializza in militare per avere gli elefanti|
|Giovanna d'Arco|3,3,3,3,4,5|Liberatrice: preferisce attaccare città già conquistate da altri; gli eserciti seguono il più forte senza superarlo; specializza in agricola|
|Federico Barbarossa|4,3,5,3,2,2|Difensivo: lascia un esercito su ogni città di confine (tenendone libero almeno 1); crea gli eserciti nella città di confine; contrattacca subito chi lo ha attaccato; specializza in militare partendo dalla capitale|
|Giulio Cesare|4,3,3,3,4,3|Con almeno 3 eserciti tiene una guardia vicino alla capitale; prende subito le città indifese e preferisce gli scontri equilibrati; specializza in commerciale|

### Come aggiungere o modificare una strategia
1. Creare una classe che estende `StrategiaBase` e implementa `pesiAzione()`.
2. Ridefinire solo i metodi di `LeaderStrategy` che servono.
3. Registrarla nel costruttore di `StrategiaLeader` con `registra(LeaderType, LeaderStrategy)`.

Un leader senza strateegia registrata usa una strategia neutra, con tutti i pesi a 3.

# Bilanciamento
I valori delle strategie e di `compensazioneOroBot` sono stati scelti tramite i consigli dell'AI dopo aver simulato molte partite tra soli bot. L'equilibrio tra i leader è ancora in fase di regolazione
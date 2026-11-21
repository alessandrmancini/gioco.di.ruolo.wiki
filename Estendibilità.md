L'idea di fondo è separare cosa fa il gioco da come viene mostrato e da dove vengono salvati i dati.
# Altri dispositivi (web, mobile)
Le uniche classi da dover riscrivere sono quelle della grafica/vista che usano JavaFX (incompatibile con altri dispositivi).
 
# Come aggiungere nuove funzionalità
## Nuovo formato di salvataggio (JSON, XML, database...)
1. Creare una classe che implementa `PartitaRepository` (salva, carica, estensione).
2. Passarla a GestoreSalvataggi al posto di SerializzazionePartitaRepository (campo salvataggi in GameController).

Modello, servizi e resto della vista non cambiano.

## Nuova mappa
- Modificare o sostituire mappa.txt (formato descritto nella pagina [[Persistenza]]): nodi con coordinate e collegamenti.
- Sostituire l'immagine di sfondo mappa_bianco_nero.png e l'immagine delle regioni regioni_id.png (nel canale rosso, il numero della città a cui appartiene ogni pixel).

Il codice non cambia: MapDefinition legge il file e MapSetupService costruisce i nodi. Se una città di partenza dei leader manca nella mappa, viene segnalato un errore.

## Nuovo leader
- `LeaderType`: aggiungere il valore e il nome in getDisplayName(). Abilità e debolezze si definiscono nei metodi già presenti (getBonusAttacco(), getBonusDifesa(), getBonusCommercio(), puoReclutare(...), ...).
- `CityType`: aggiungere le città di partenza del leader (una con capital = true) e i relativi nodi in mappa.txt.
- `UnitFactory.creaUnitaSpeciale(...)`: statistiche dell'unità speciale.
- `GameSetUpService.getStartingProfile(...)`: situazione di partenza della fazione.
- `GameInfo.difficolta(...)` e `GameInfo.abilita(...)`: testi mostrati nella legenda e nella schermata "Nuova partita".
- `TurnService.compensazioneOroBot(...)`: oro di bilanciamento quando il leader è controllato da un bot.
- `MapView.colorOf(...)`: colore della fazione sulla mappa.
- Ritratto in src/main/resources/it/unicam/cs/mpgc/rpg125715/leaders/<nome_del_leader>.png (nome dell'enum in minuscolo).
- Strategia del bot: una classe che estende StrategiaBase, ridefinendo solo i metodi di LeaderStrategy che servono (gli altri hanno già un comportamento di default), e una riga registra(...) nel costruttore di StrategiaLeader. Se manca, il bot usa comunque una strategia neutra.

Le switch su LeaderType dei punti 1 e 3–7 coprono tutti i valori senza default, quindi il compilatore segnala subito i punti da completare. La schermata "Nuova partita", la creazione della partita e il punteggio leggono l'elenco con LeaderType.values() e CityType.values(), quindi si adattano da soli.

## Nuovo tipo di unità
- `UnitType`: aggiungere il valore.
- `UnitFactory.creaUnita(...)`: attacco e difesa.
- `RecruitmentService`: costo base in costoUnita(...) e città che la possono reclutare in puoReclutareDaCitta(...).
- `LeaderType.puoReclutare(...)`: quali leader la possono reclutare.
- `Army.rimuoviUnitaPerPriorita(...)`: posizione nell'ordine in cui si perdono le unità in battaglia.

Il compilatore segnala le switch dei punti 2, 3 e 4. Il punto 5 non è una switch e va aggiornato a mano.

## Nuove regole o nuovi bonus di battaglia

Tutto il calcolo è in BattleService (bonus dei leader, delle città, dell'assedio, perdite). Il tiro del dado passa per DiceRoller: per un dado diverso, per esempio con altre facce o con eventi speciali, basta una nuova implementazione passata al costruttore di BattleService in ServiziPartita.

## Nuova modalità di vittoria
1. VictoryMode: aggiungere il valore con nome e descrizione. Compare da solo nella schermata "Nuova partita".
2. TurnService.fineTurno(...): condizione di fine partita della nuova modalità.
3. EsitoPartitaService: come si decide il vincitore.

## Nuovi livelli o specializzazioni delle città

CityLevel e CitySpecialization sono enum. Gli effetti sono raccolti nei servizi che li usano: ConstructionService (costi di miglioramento), RecruitmentService (sconti), BattleService.calcolaBonusDifesaTerritorio(...) (difesa), PunteggioService (punti) e TurnService (produzione di oro).

# Funzionalità previste per versioni future
In `LeaderType` ci sono metodi documentati come "non ancora usato nel gioco":
|Metodo|Effetto previsto|
|---|---|
|`haMobilitaMaggiore()`|Alessandro Magno: +1 movimento|
|`rischioRibellioneLontananza()`|Alessandro Magno: le città lontane senza guarnigione possono ribellarsi|
|`mobilitaRidottaConElefanti()`|Annibale: eserciti con elefanti più lenti|
|`haInstabilitaImperiale()`|Federico Barbarossa: le città conquistate impiegano un turno in più a stabilizzarsi|
Per attivarli basta usarli nel servizio che gestisce quella regola (esempio: `MovementService` per il movimento)
 
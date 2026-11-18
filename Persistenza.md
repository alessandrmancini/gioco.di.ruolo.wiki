Il gioco legge e scrive due tipi di dati:
- la mappa, letta da un file di testo all'avvio di ogni partita.
- le partite salvate, scritte e lette su richiesta del giocatore.

# Salvataggio delle partite

## Interfaccia `PartitaRepository`
il resto del fioco dipende solo da questa interfaccia:
```bash
public interface PartitaRepository {
    void salva(Game game, Path file) throws IOException;
    Game carica(Path file) throws IOException;
    String estensione();   // per esempio ".rpg"
}
```
Per salvarlo in un altro formato basta scrivere una nuova implementazione e passarla a `GestoreSalvataggi` in `GameController`. Il modello e i servizi non cambiano.

## Implementazione: `SerializzazionePartitaRepository`
Usa la serializzazione Java.
Tutte le classi del modello implementano `Serializable` e dichiarano: `Game`, `Player`, `Territory`, `City`, `Location`, `Army`, `Unit`, `Ribellione`.
Basta quindi salvare l'oggetto `Game`: vengono salvati con lui tutti gli oggetti collegati.

## Controlli al caricamento:
- L'intestazione deve essere quella giusta, altrimenti il file non viene caricato.
- La versione deve essere supportata.
- Un filtro di deserializzazione accetta solo le classi del gioco e quelle base di Java. Questo protegge da file manomessi che contengono altre classi.
- Gli errori diventano `IOException` con un messaggio leggibile.

## Uso dell'interfaccia
- Salva partita: disponibile solo durante il turno di un giocatore umano e se la partita non è finita. Se manca l'estensione .rpg viene aggiunta in automatico
- Carica partita: non disponibile mentre stanno giocando i bot. Dopo il caricamento:
  1. i servizi vengono ricreati con `ServiziPartita.perPartitaCaricata(game)`;
  2. al suo interno `IdGenerator.allineaA(game)` porta i contatori degli id oltre gli id già presenti, così i nuovi eserciti non avranno id duplicati
  3. la partita riprende dal giocatore di turno; se tocca a un bot ripartirà da solo.

# Caricamento della mappa: `MapDefinition`
La mappa è nel file di testo `mappa.txt`.
## Formato del txt:
```bash
# commento
N <id> <x> <y> [nome città]     # nodo, con coordinate in pixel sull'immagine della mappa
E <id1> <id2>                   # collegamento (in entrambe le direzioni)
```
### esempio:
```bash
N 4 253 329 Roma
N 8 261 289 Vienna
E 4 8
```
- le righe vuote e quelle che iniziano con `#` sono ignorate
- un id duplicato o una riga sconosciuta provocano un errore che indica il numero di riga
- `MapSetUpService` crea poi le `Location` e collegamenti e colloca ogni città nel nodo con il suo nome. Se una città dei leader non è nella mappa, viene segnalato un errore

Per cambiare la mappa basta modificare il file. Le coordinate devono corrispondere all'immagine di sfondo e i nomi delle città devono essere quelli di CityType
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
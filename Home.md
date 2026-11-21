Conquest è un gioco di strategia a turni, scritto in Java 21 con interfaccia grafica JavaFX. Mescola la gestione delle città con battaglie risolte con i dadi.

Partecipano sempre 8 fazioni storiche, ognuna guidata da un leader con un'abilità e una debolezza. All'inizio si decide quante fazioni sono controllate da giocatori umani, che giocano a turno sullo stesso computer, le altre sono controllate dai bot. Lo scopo del gioco è conquistare città, svilupparle e sconfiggere gli avversari. Ci sono due modalità di vittoria: a punti (massimo 30 round) o per conquista totale della mappa.


### Indice

|Pagina | Contenuto|
| --- | --- |
| Regole del gioco | Turno, eserciti, battaglie, città, reclutamento, ribellioni, vittoria |
| Leader e fazioni | Gli 8 leader: abilità, debolezze, città iniziali |
| Architettura e classi | Organizzazione del codice: modello, servizi, vista e controller |
| Bot e strategie | Come decidono i bot e le strategie dei singoli leader |
| Persistenza | Salvataggio e caricamento delle partite e caricamento della mappa |
|Test|Descrizione dei test|
|Strumenti AI|Dichiarazione di uso|

## Avvio rapido

```bash
git clone https://github.com/alessandrmancini/gioco.di.ruolo.git
cd gioco.di.ruolo
./gradlew run        # su Windows: gradlew.bat run
```
Serve Java 21. Gradle non serve installarlo perchè è incluso il wrapper ./gradlew

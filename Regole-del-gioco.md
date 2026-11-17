Questa pagine descrive le regole come sono implementate nel codice.

# Preparazione
- Partecipano sempre tutti gli 8 leader. All'inizio si sceglie quanti sono umani (e con che leader giocare).
- Si sceglie la modalità di vittoria: **A punti** o **Conquista totale**
- Ogni fazione parte con:
  * le proprie città iniziali (da 3 a 5 a seconda del leader), tutte a livello _Accampamento_ (fa eccezione solo la capitale di Qin che parte a _Avamposto_
  * 10 oro
  * un esercito nella capitale con 2 Fanterie, 1 Cavalleria e 1 unità speciale. Annibale ha 1 elefante al posto della speciale
- I bot ricevono 2 nemici dichiarati, scegli tra le fazioni più vicine

# La mappa
La mappa è un grafo di 46 nodi collegati da 53 collegamenti
- 32 nodi contengono una città, gli altri sono luoghi di passaggio
- un esercito si muove solo verso un nodo collegato a quello in cui si trova

# Il turno

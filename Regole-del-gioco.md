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
I giocatori giocano uno alla volta. Un round termina quando tutti i giocatori ancora in gioco hanno fatto il proprio turno.
All'inizio del turno di un giocatore:
1. tutti i suoi eserciti possono di nuovo muovere.
2. si aggiornano le ribellioni.
3. riceve l'oro del turno.

Durante il turno può fare quante azioni vuole, nell'ordine che preferisce:
- muovere ciascun esercito di un nodo, eventualmente attaccando
- reclutare unità
- creare un nuovo esercito
- migliorare o specializzare una città
- fondare una città, se non ne ha più

Finché non ha attaccato o conquistato può usare _Annulla Spostamento_ sull'ultimo movimento.
> nel primo turno di ogni giocatore non si può attaccare.

# Oro
Dal secondo round, all'inizio del proprio turno ogni giocatore riceve:
- 5 oro di base
- un bonus per ogni città specializzata, che dipende dal livello

| Specializzazione | Accampamento | Avamposto | Città | Metropoli |
| --- | --- | --- | --- | --- |
| Commerciale | +1 | +2 | +2 | +3 |
| Agricola | +1 | +1 | +2 | +2 |

- I bonus commerciali sono modificati anche dai leader: Elisabetta +1, Giovanna D'Arco -1
- Le città in ribellione non producono oro. Da 2 turni di ribellione in poi costano 1 oro a turno ciascuna.

# Città
Livelli e costi di miglioramento:

| Da -> A | Costo|
| --- | --- |
|Accampamento -> Avamposto|3 oro|
|Avamposto -> Città| 4 oro|
|Città -> Metropoli | 6 oro|

Attila può portare a Metropoli solo la capitale

## Specializzazioni
scegliere o cambiare la specializzazione costa **2 oro**
|Specializzazione| Effetti|
|---|---|
|Militare | +2 difesa nelle battaglie in città; unità -1 oro; senza nessuna città militare il rischio di ribellione aumenta; necessaria per reclutare gli elefanti (sono Annibale)|
|Commerciale | oro extra a ogni turno |
|Agricola |oro extra a ogni turno|

## Capitale
Se un giocatore perde la capitale, ne viene nominata automaticamente un'altra: la città di livello più alto e, a parità di livello, in ordine commerciale > militare > agricola 

# Eserciti
- Massimo 6 eserciti per giocatore
- In un nodo può esserci un solo esercito per giocatore e al massimo due eserciti in tutto.
- Nuovo esercito: nasce in una propria città senza propri eserciti e senza nemici, con 3 Fanterie e 1 Cavalleria; gratuito se non si ha nessun esercito, altrimenti costa 2^n oro, dove n è il numero di eserciti posseduti (2,4,8,16,32).

## Reclutamento
Si recluta in una propria città dove c'è un proprio esercito e che non è in ribellione. L'unità si aggiunge a quell'esercito.

### Unità
|Unità | Attacco/Difesa | Costo base| Dove si recluta|
|---|---|---|---|
|Fanteria | 2/2| 2| da Avamposto in su|
|Cavalleria| 3/1| 3 | da Avamposto in su|
|Assedio | 2/1 (+ bonus contro le città)| 4 | da Avamposto in su|
|Speciale | dipende dal leader| 6 | solo Città o Metropoli|
|Elefanti | 4/3| 5| solo Annibale, in una città militare|

Sconti sul costo
- Città -1, Metropoli -2, specializzazione Militare -1.
- Il costo non scende mai sotto la metà del costo base, arrotondata per eccesso.
- Giulio Cesare paga +1 su tutte le unità tranne le Speciali

# Battaglie
Una battaglia avviene quando un esercito entra in un nodo dove c'è un esercito nemico.

## Calcolo
```bash
Attaccante = round (( somma attacco unità + bonus leader in attacco + bonus assedio) * dado)
Difensore = round (( somma difesa unità + bonus leader in difesa + bonus città)* dado)
```
- Vince il totale più alto; in caso di parità vince il difensore
- Bonus città: 
  * Avamposto +1
  * Città +2
  * Metropoli +4
  * Militare +2
- Bonus assedio: ogni unità d'assedio da +2 contro una Citta e +3 contro una Metropoli
- Bonus leader: 
  * Attila +2 in attacco
  * Elisabetta -1 in attacco
  * Federico Barbarossa +3 in difesa

## Dadi
|Faccia | 1 | 2|3|4|5|6|
|---|---|---|---|---|---|---|
|Normale | x0.8 | x0.9| x1.0| x1.1| x1.2| x1.3|
|Giulio Cesare | x1.0 | x1.0| x1.1| x1.2| x1.3| x1.5|
|Qin Shi Huang| x0.8| x0.8| x1.0 | x1.0 | x1.1 | x1.1|

## Perdite
- Chi vince perde il 15% delle unità.
- Lo sconfitto perde:
  * il 25% delle unità (almeno 1)
  * il 50% se il totale nemico è almeno 1.3 volte il suo;
  * tutte le unità se il totale è almeno il doppio del suo.

Le unità perse vengono tolte in quest'ordine: Fanterie, Cavallerie, Assedio, Elefanti, Speciali

## Dopo la battaglia
- L'esercito sconfitto si ritira in una propria città vicina libera oppure in un nodo vicino libero senza città
- Se non può ritirarsi (o non ha più unità) viene distrutto. Ricompare nella capitale, o in un'altra propria città libera, con 1 Fanteria e 1 Speciale. L'esercito ricomparso non può muovere fino al prossimo turno del proprietario.
- Se vince l'attaccante e nel nodo c'è una città, la conquista.

# Conquista e fondazione
- Entrando in una città nemica senza esercito a difenderla, la si conquista subito
- Una città conquistata mantiene livello e specializzazione e perde l'eventuale ribellione
- chi perde l'ultima città ma ha ancora un esercito, resta in gioco. Con **Fonda città** può trasformare in città il nodo senza città in cui si trova un suo esercito
- Un giocatore senza città e senza eserciti è sconfitto

# Ribellioni
All'inizio di ogni turno (escluso il primo) si calcola la probabilità di una nuova ribellione:

|Causa| Probabilità|
|---|---|
|Nessuna città con un proprio esercito| +20%|
|Tutte le città sono Accampamenti| +10%|
|Nessuna città militare| +15%|
|Un esercito di Giovanna d'Arco accanto a una propria città| +20%|
- La ribellione colpisce una città senza esercito; se tutte hanno un esercito, colpisce quella con l'esercito piò piccolo
- Una città in ribellione non produce oro e non recluta
- Si seda tenendo sulla città un esercito con almeno 4 unità
- Dopo 2 turni costa 1 oro a turno. Dopo 4 turni la città diventa **indipendente**: chiunque può conquistarla, ma l'ex proprietario non può riprenderla nello stesso turno.

# Come si vince
## Conquista totale
Non c'è limite di round: vince chi resta l'ultimo giocatore in gioco.

## A punti
Si giocano al massimo 30 round. Alla fine vince chi ha più punti.
|Voce|Punti|
|---|---|
|Ogni capitale iniziale controllata (anche la propria) | +5|
|Metropoli | +3|
|Città|+2|
|Avamposto| +1|
|Ogni 2 battaglie vinte| +1|
|Più oro di tutti| +3|
|Più città di tutti| +2|
|Ogni città in ribellione a fine partita| -1|

A parità di punti vince chi ha più città, poi chi ha più oro. Se resta un solo giocatore, la partita finisce subito anche in questa modalità.

# Fine anticipata
Se tutti i giocatori umani sono stati sconfitti, in entrambe le modalità, la patita termina.
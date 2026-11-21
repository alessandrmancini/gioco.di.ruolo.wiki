Durante lo sviluppo del progetto ho usato strumenti di intelligenza artificiale come supporto: per generare risorse grafiche, discutere le scelte di progettazione, scrivere e rivedere parti di codice e bilanciare il gioco. Ho letto, adattato e inserito a mano nel progetto il codice e i testi proposti.

|Area|Uso dell'AI|
|---|---|
|Mappa|Immagine di sfondo e colorazione delle regioni|
|Bot|Codice dei bot e simulazioni per il bilanciamento|
|Ottimizzazione delle classi|Pulizia del codice, prestazioni e correzione dei bug|
|Architettura|Divisione delle responsabilità secondo i principi SOLID|
|Documentazione (Javadoc)|Commenti delle classi e dei metodi e wiki|
|Test| Supervisione nella creazione e generazione dei metodi più semplici|

# Mappa
- Immagine di sfondo della mappa (`mappa_bianco_nero.png`)
- Colore dei territori: aiuto nella creazione delle classi che colorano le regioni in base al proprietario e le aggiornano durante la partita(`regioni_id.png`, `MapView`)

# Bot
- Codice dei bot: aiuto a scrivere al meglio sia i servizi sia le strategie dei singoli leader
- Bilanciamento: simulazioni di molte partite giocate solo da bot, per misurare quanto spesso vince ogni leader e regolare abilità, strategie e oro di compensazione dei bot

# Ottimizzazione delle classi
- Revisione del codice per trovare parti inutilizzate o diplicate
- Correzione dei bug emersi dalla revisione
- Prestazioni: in `MapView` l'immagine delle regioni colorate ora viene ricalcolata solo quando una città cambia proprietario

# Architettura
- Divisione di `GameController`, che era diventato troppo grande, in classi con una sola responsabilità:

|Classe|Responabilità|
|---|---|
|ServiziPartita|Crea e collega tutti i servizi|
|ImpostazionePartitaView|Schermata "Nuova partita"|
|EsecutoreTurniBot|esecuzione dei turni dei bot con pause e animazioni|
|GestoreSalvataggi|Salvataggio e caricamento delle partite|
|PannelloGiocatori|Elenco dei giocatori nel pannello laterale|
|RegistroPartita|Registro testuale della partita|
|Dialoghi|Finestre secondarie (tutorial, legenda, fine partita)|
|ConvertitoriTesto|Testo mostrato nelle ComboBox|

- Principi SOLID applicati

# Documentazione 
- Commenti Javadoc per le classi e per i metodi pubblici principali
- Pagine di questa Wiki: aiuto nella st3esura e nell'organizzazione dei contenuti
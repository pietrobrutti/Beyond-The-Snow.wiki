# Persistenza dei dati

La gestione della persistenza dei dati è stata progettata per garantire il salvataggio permanente dei record di gioco e la conservazione delle statistiche delle partite giocate (vittorie per tempo impiegato e tentativi per numero di rune recuperate).

---

## 1. Struttura e Modellazione dei Dati

La rappresentazione dei record di partita è affidata al package `it.unicam.cs.mpgc.rpg130663.beyondthesnow.model`:

- **Disaccoppiamento dalla logica e dalla UI**: I dati statistici della partita (es. nome del giocatore, esito della missione, numero di rune raccolte, tempo impiegato) sono modellati in modo completamente indipendente dai componenti grafici JavaFX.
- **Integrità dei dati**: Le informazioni registrate al termine di ogni partita vengono incapsulate e serializzate in modo sicuro per evitare alterazioni accidentali durante la lettura o la scrittura.

---

## 2. Gestione I/O (`ScoreManager`)

Le operazioni di lettura e scrittura su disco sono gestite in modo centralizzato dalla classe `ScoreManager`[cite: 2].

- **Formato di memorizzazione**: I dati vengono serializzati e memorizzati in formato **JSON**, rendendo il file di salvataggio leggibile, leggero e facilmente ispezionabile.
- **Disaccoppiamento (SRP)**: In conformità al *Single Responsibility Principle*, `ScoreManager` si occupa esclusivamente dell'I/O su file[cite: 2]. Il `GameController`[cite: 2] invoca semplicemente i metodi di salvataggio al termine della partita senza doversi occupare dei dettagli di formattazione o gestione dello stream su disco.
- **Gestione delle Eccezioni**: Le operazioni di lettura e scrittura gestiscono in modo sicuro eventuali errori di I/O (es. file assente al primo avvio), garantendo che l'applicazione non subisca interruzioni.

### Flusso di Salvataggio
1. Al termine della partita — sia in caso di vittoria (recupero di tutte e 5 le Rune Magiche) sia in caso di sconfitta (esaurimento di HP o Resistenza al Gelo) — il `GameController`[cite: 2] interviene per registrare l'esito.
2. Viene richiamato il metodo dedicato di `ScoreManager`[cite: 2] passando i parametri della sessione (nome giocatore, rune raccolte, tempo impiegato ed esito).
3. I dati vengono aggiornati, ordinati (vittorie ordinate per tempo crescente, tentativi per rune decrescenti) e salvati nel file JSON di persistenza.

---

## 3. Visualizzazione della Classifica

Le schermate dell'interfaccia trasformano i dati grezzi memorizzati nel file JSON in informazioni visive chiare per l'utente:

- All'apertura della sezione Classifica (accessibile dal `MainMenuView` o dalle schermate finali `VictoryView` e `GameOverView`[cite: 2]), il `GameController`[cite: 2] richiede a `ScoreManager`[cite: 2] il caricamento dei record salvati.
- La View riceve la lista dei punteggi già ordinati e li espone all'interno della UI tematizzata, distinguendo chiaramente tra le partite vinte e i tentativi effettuati.
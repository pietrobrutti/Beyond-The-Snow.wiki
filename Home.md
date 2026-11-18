# Wiki di Beyond the Snow: Niflheim

**Beyond the Snow: Niflheim** è un videogioco RPG tattico a griglia 2D sviluppato in Java e JavaFX. Il gioco offre un'esperienza di esplorazione, sopravvivenza e combattimento all'interno di una mappa di gioco (10x10). Lo scopo del giocatore è quello di guidare l'Eroe attraverso le lande ghiacciate di Niflheim per sopravvivere al freddo estremo e recuperare le 5 Rune Magiche necessarie a spezzare il maleficio del Re dei Ghiacci, affrontando diverse creature ostili lungo il percorso.

---

## 1. Meccaniche di gioco

- **Mappa esplorabile (10x10)**:
  - La generazione della mappa di gioco è randomica e completamente diversa partita per partita.
  - Il posizionamento delle creature ostili e delle risorse avviene in maniera dinamica.
  - Sono esclusi dalla generazione casuale l'eroe, gli accampamenti, le creature chiave e l'obiettivo finale delle rune.
- **Combattimento Eroe VS Nemici**:
  - Scontri gestiti da cicli temporizzati o a turni strategici all'interno della schermata dedicata (`BattleView`).
  - L'Eroe può scegliere di attaccare, usare abilità magiche o difendersi dagli attacchi delle creature ostili.
- **Varietà di Nemici**:
  - Presenza di tipologie distinte di nemici (creature del gelo, giganti, spiriti, ecc.).
  - Ciascun nemico è caratterizzato da statistiche di attacco, punti vita, frequenza d'azione e glow visivo differenti.
- **Gestione della sopravvivenza (HP e Gelo)**:
  - Monitoraggio costante di una doppia statistica vitale: **Punti Vita (HP)** e **Resistenza al Gelo**. L'esaurimento di *una qualsiasi* di queste due risorse conduce direttamente alla schermata di sconfitta (`GameOverView`).
  - Sfruttamento degli accampamenti e della magia del fuoco sparsi sulla mappa per non soccombere al freddo estremo.
- **Classifica e persistenza JSON**:
  - Salvataggio automatico dei dati della partita nel file JSON tramite `ScoreManager`.
  - La classifica ordina i giocatori in base alle vittorie (per tempo impiegato) e ai tentativi (per rune raccolte).
- **Controlli per movimento**:
  - Sviluppo di controlli flessibili per la gestione del movimento reattivo in tempo reale dell'Eroe sulla griglia.
  - Possibilità di muoversi fluidamente attraverso le frecce direzionali o con i tasti WASD della tastiera.
- **Guida e Regole Integrate**:
  - Schermata di supporto interattiva accessibile direttamente per consultare le meccaniche e gli obiettivi della missione.

---

## 2. Requisiti Architetturali

Il progetto è stato sviluppato in conformità con i requisiti del corso di Modellazione e Gestione della Conoscenza / Programmazione Avanzata, adottando:

- **Pattern MVC (Model-View-Controller)**:
  - Separazione netta delle responsabilità tra i livelli applicativi.
  - Il Model non deve dipendere da JavaFX.
  - La View gestisce solo l'interfaccia grafica ed espone le callback.
  - Il Controller coordina il flusso di gioco e l'interazione.
- **Principi SOLID**:
  - Progettazione orientata all'estendibilità e alla manutenibilità.
  - Rispetto rigoroso di tutti i principi (SRP, OCP, LSP, ISP, DIP).
- **Interfaccia grafica e Persistenza**:
  - UI modulare sviluppata in JavaFX con codice grafico strutturato sia tramite fogli di stile CSS tematizzati (per riutilizzare gli stili) sia inline per i componenti dinamici.
  - Sistema di salvataggio e caricamento permanente dei dati tramite classifica JSON.
- **Estendibilità Future Release**:
  - Architettura predisposta per facilitare l'integrazione di nuove funzionalità e la portabilità su più dispositivi.
- **Gestione delle Consegne e Build System**:
  - Package obbligatorio: `it.unicam.cs.mpgc.rpg130663.beyondthesnow`.
  - Build System: Progetto gestito tramite Gradle con supporto ai comandi `./gradlew build` e `./gradlew run` da qualsiasi terminale.
  - Version Control: Repository GitHub pubblico contenente il codice sorgente.
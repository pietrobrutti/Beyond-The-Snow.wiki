# Architettura e Responsabilità 

L'architettura del software è stata progettata seguendo rigorosamente il pattern **MVC (Model-View-Controller)** e applicando i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito, altamente manutenibile e predisposto all'estendibilità futura dell'applicazione.

---

## 1. Pattern MVC (Model-View-Controller)

La struttura del progetto all'interno del package `it.unicam.cs.mpgc.rpg130663.beyondthesnow` si articola nei tre componenti principali[cite: 2]:

### Model (`model`)
- **Responsabilità**: Gestisce esclusivamente la logica di dominio, lo stato di gioco, le regole di sopravvivenza e i dati applicativi.
- **Separazione delle dipendenze**: Il package del Model è completamente agnostico rispetto all'interfaccia grafica (JavaFX), rendendo la logica di gioco pulita e indipendente.
- **Classi principali**:
  - `GameEngine`: Gestisce il motore di gioco, il loop temporizzato e il coordinamento generale dello stato e delle dinamiche di gioco[cite: 2].
  - `Player`: Rappresenta l'eroe protagonista, gestendone gli attributi di stato, i parametri vitali e i movimenti sulla mappa[cite: 2].
  - `ScoreManager`: Classe di utilità che gestisce le operazioni di lettura e scrittura su file per la persistenza dei record e della classifica[cite: 2].
  - **Sottopackage `grid`**[cite: 2]:
    - `GridMap`: Gestisce la griglia 10x10, la validazione dei movimenti, le collisioni e le condizioni di vittoria/sconfitta applicando copie difensive per proteggere lo stato interno (*Encapsulation*)[cite: 2].
    - `Position`: Modella le coordinate spaziali all'interno della griglia bidimensionale[cite: 2].
    - `CellType`: Enumeratore che definisce le tipologie di celle presenti sulla mappa di gioco[cite: 2].

### View (`view`)
- **Responsabilità**: Gestisce la resa visiva dei componenti grafici JavaFX, i layout e l'interazione diretta con l'utente[cite: 2].
- **Inversione del Controllo**: Le classi della View non contengono logica di business ma espongono meccanismi di callback che delegano la gestione degli eventi esterni al Controller.
- **Classi principali**:
  - `MainMenuView`: Schermata di avvio e menu principale dell'applicazione[cite: 2].
  - `GameView`: Rappresentazione grafica della griglia di gioco (10x10) e dell'HUD di esplorazione[cite: 2].
  - `BattleView`: Interfaccia dedicata agli scontri e alle meccaniche di combattimento[cite: 2].
  - `VictoryView`: Schermata finale visualizzata in caso di successo[cite: 2].
  - `GameOverView`: Schermata finale visualizzata in caso di sconfitta[cite: 2].

### Controller (`controller`)
- **Responsabilità**: Agisce da coordinatore (ponte) tra il Model e le View[cite: 2].
- **Gestione Flusso**: Intercetta gli eventi sollevati dalla View, aggiorna gli stati interni del Model e gestisce il flusso di esecuzione dell'applicazione.
- **Classi principali**:
  - `GameController`: Coordina la logica di interazione tra l'interfaccia utente, la mappa di gioco e gli eventi di esplorazione e combattimento[cite: 2].

---

## 2. Principi SOLID e Design Pattern Applicativi

### Single Responsibility Principle (SRP)
Ogni classe risponde ad un'unica responsabilità ben definita:
- `ScoreManager` si occupa unicamente della persistenza dei punteggi[cite: 2].
- `GridMap` è responsabile soltanto della logica spaziale e delle regole di posizionamento sulla scacchiera 10x10[cite: 2].
- Le classi nel package `view` si limitano alla gestione dei componenti visivi JavaFX senza calcolare esiti o stati di gioco[cite: 2].

### Open/Closed Principle (OCP)
L'architettura è aperta alle estensioni ma chiusa alle modifiche:
- La struttura delle entità e della griglia consente di aggiungere nuove funzionalità o varianti di celle senza dover alterare il codice core esistente.

### Liskov Substitution Principle (LSP) e Interface Segregation
- Le componenti e le strutture dati sono state progettate per garantire sostituibilità e interfacce mirate, evitando dipendenze superflue tra i moduli.

### Design Pattern Utilizzati
- **Model-View-Controller (MVC)**: Pattern architetturale primario per la separazione netta tra logica e interfaccia grafica[cite: 2].
- **Observer / Callback Pattern**: Implementato tramite listener e associazioni funzionali tra le View e il Controller per la gestione reattiva degli input utente.
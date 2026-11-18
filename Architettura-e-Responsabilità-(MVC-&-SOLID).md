# Architettura e Responsabilità (MVC & SOLID)

L'architettura del software è stata progettata seguendo rigorosamente il pattern **MVC (Model-View-Controller)** e applicando i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito, altamente manutenibile e predisposto all'estendibilità futura dell'applicazione.

---

## 1. Pattern MVC (Model-View-Controller)

La struttura del progetto all'interno del package `it.unicam.cs.mpgc.rpg130663.beyondthesnow` si articola nei tre componenti principali:

### Model (`model`)
- **Responsabilità**: Gestisce esclusivamente la logica di dominio, lo stato di gioco, le regole di sopravvivenza e i dati applicativi.
- **Separazione delle dipendenze**: Il package del Model è completamente agnostico rispetto all'interfaccia grafica (JavaFX), rendendo la logica di gioco pulita, indipendente e testabile autonomamente.
- **Classi principali**:
  - `GameEngine`: Gestisce il motore di gioco, il loop temporizzato e il coordinamento generale dello stato e delle dinamiche di gioco.
  - `Player`: Rappresenta l'eroe protagonista, gestendone gli attributi di stato, i parametri vitali (HP e Resistenza al Gelo) e i movimenti sulla mappa.
  - `ScoreManager`: Classe di utilità che gestisce le operazioni di lettura e scrittura su file per la persistenza dei record e della classifica.
  - **Sottopackage `grid`**:
    - `GridMap`: Gestisce la griglia 10x10, la validazione dei movimenti, le collisioni e le condizioni di vittoria/sconfitta. Implementa **copie difensive** per restituire collezioni e posizioni immutabili, proteggendo rigorosamente lo stato interno da modifiche esterne non autorizzate (*Encapsulation*).
    - `Position`: Modella le coordinate spaziali all'interno della griglia bidimensionale.
    - `CellType`: Enumeratore che definisce le tipologie di celle presenti sulla mappa di gioco.

### View (`view`)
- **Responsabilità**: Gestisce la resa visiva dei componenti grafici JavaFX, i layout e l'interazione diretta con l'utente.
- **Inversione del Controllo**: Le classi della View non contengono alcuna logica di business o calcolo di stato, ma espongono meccanismi di callback e listener che delegano la gestione degli eventi esterni direttamente al Controller.
- **Classi principali**:
  - `MainMenuView`: Schermata di avvio e menu principale dell'applicazione.
  - `GameView`: Rappresentazione grafica della griglia di gioco (10x10) e dell'HUD di esplorazione.
  - `BattleView`: Interfaccia dedicata agli scontri e alle meccaniche di combattimento.
  - `VictoryView`: Schermata finale visualizzata in caso di successo.
  - `GameOverView`: Schermata finale visualizzata in caso di sconfitta.

### Controller (`controller`)
- **Responsabilità**: Agisce da coordinatore (ponte) sicuro tra il Model e le View.
- **Gestione Flusso**: Intercetta gli eventi sollevati dalla View, aggiorna gli stati interni del Model ed evita l'accoppiamento stretto tra i componenti grafici e le regole di dominio.
- **Classi principali**:
  - `GameController`: Coordina la logica di interazione tra l'interfaccia utente, la mappa di gioco e gli eventi di esplorazione e combattimento.

---

## 2. Principi SOLID e Design Pattern Applicativi

### Single Responsibility Principle (SRP)
Ogni classe risponde ad un'unica responsabilità ben definita:
- `ScoreManager` si occupa unicamente della persistenza dei punteggi su file.
- `GridMap` è responsabile soltanto della logica spaziale e delle regole di posizionamento sulla scacchiera 10x10.
- Le classi nel package `view` si limitano alla gestione dei componenti visivi JavaFX senza calcolare esiti o stati di gioco.

### Open/Closed Principle (OCP)
L'architettura è aperta alle estensioni ma chiusa alle modifiche:
- La struttura delle entità e della griglia consente di aggiungere nuove funzionalità o varianti di celle senza dover alterare il codice core esistente.

### Liskov Substitution Principle (LSP) e Interface Segregation (ISP)
- Le componenti e le strutture dati sono state progettate per garantire sostituibilità e interfacce mirate, evitando dipendenze superflue tra i moduli e disaccoppiando la UI dal Model tramite astrazioni e callback.

### Design Pattern Utilizzati
- **Model-View-Controller (MVC)**: Pattern architetturale primario per la separazione netta tra logica e interfaccia grafica.
- **Observer / Callback Pattern**: Implementato tramite listener e associazioni funzionali tra le View e il Controller per la gestione reattiva degli input utente in tempo reale.
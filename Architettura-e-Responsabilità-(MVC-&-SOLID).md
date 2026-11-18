# Architettura e Responsabilità (MVC & SOLID)

L'architettura del software è stata progettata seguendo rigorosamente il pattern **MVC (Model-View-Controller)** e applicando i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito, altamente manutenibile e predisposto all'estendibilità futura dell'applicazione.

---

## 1. Pattern MVC (Model-View-Controller)

La struttura del progetto si articola nei tre componenti principali dell'architettura MVC:

### Model (`model`)
- **Responsabilità**: Gestisce esclusivamente la logica di dominio, lo stato di gioco e i dati applicativi.
- **Separazione delle dipendenze**: Il package del Model è completamente agnostico rispetto all'interfaccia grafica (JavaFX), rendendo la logica di gioco pulita e indipendente.
- **Classi principali**:
  - `Character`: Classe astratta base per i personaggi del gioco.
  - `Hero`: Rappresenta l'eroe protagonista, con attributi vitali (HP e Resistenza al Gelo), coordinate e logiche di potenziamento.
  - `Enemy`: Rappresenta le creature ostili e mitologiche con statistiche dedicate, percorsi delle risorse grafiche e intervalli d'azione.
  - `Rune`: Modella le 5 Rune Magiche sparse nel mondo di gioco da recuperare per vincere.
  - `Camp`: Rappresenta gli accampamenti utili per la sopravvivenza e la rigenerazione del calore.
  - `SaveData`: Data Transfer Object (DTO) immutabile che modella i dati statistici delle partite da salvare.
  - `ScoreManager`: Classe di utilità che gestisce le operazioni di lettura e scrittura su file JSON per la persistenza dei record e della classifica.
  - `GridMap`: Classe che gestisce la griglia 10x10, la validazione dei movimenti, le collisioni, i confini e le condizioni di vittoria. Applica copie difensive per proteggere lo stato interno (*Encapsulation*).
- **Enumeratori**:
  - `EnemyType`: Enumeratore che censisce tutte le tipologie di nemici presenti nel gioco.
  - `CellType`: Enumeratore che definisce i tipi di elementi sulla mappa (HERO, ENEMY, RUNE, CAMP, EMPTY, ecc.).

### View (`view`)
- **Responsabilità**: Gestisce la resa visiva dei componenti grafici JavaFX, i layout e l'interazione diretta con l'utente.
- **Inversione del Controllo**: Le classi della View non contengono alcuna logica di business o decisionale. Non elaborano dati ma espongono meccanismi di callback che delegano la gestione degli eventi esterni al Controller.
- **Classi principali**:
  - `WelcomeView`: Schermata di avvio, inserimento nome eroe e presentazione della lore.
  - `GameView`: Rappresentazione grafica della griglia di gioco (10x10), dell'HUD e dei movimenti.
  - `BattleView`: Interfaccia dedicata al combattimento strategico a turni (barre vita/gelo, pulsanti d'azione, magia del fuoco).
  - `VictoryView`: Schermata finale per la vittoria (completamento della raccolta delle 5 rune).
  - `GameOverView`: Schermata finale per la sconfitta (esaurimento HP o Gelo).
  - `LeaderboardView`: Tabella di visualizzazione dei record e delle partite passate (distinte tra vittorie e tentativi).
  - `RulesView`: Guida e regole integrate del gioco.

### Controller (`controller`)
- **Responsabilità**: Agisce da coordinatore (ponte) tra il Model e le View.
- **Gestione Flusso**: Intercetta gli eventi sollevati dalla View, aggiorna gli stati interni del Model, gestisce i timer di gioco e determina il passaggio tra le varie schermate (`Stage`).
- **Classi principali**:
  - `GameController`: Gestisce l'avvio dell'applicazione, il ciclo di esplorazione della mappa 10x10, il tracciamento dello stato di sopravvivenza e il cambio delle schermate.
  - `BattleController`: Gestisce il loop di combattimento, calcolando i turni, gestendo gli input di attacco/difesa/magia dell'Eroe e decretando l'esito dello scontro.

---

## 2. Principi SOLID e Design Pattern Applicativi

### Single Responsibility Principle (SRP)
Ogni classe risponde ad un'unica responsabilità ben definita:
- `ScoreManager` si occupa unicamente della persistenza su file JSON.
- `GridMap` è responsabile soltanto della logica spaziale e delle regole di posizionamento sulla griglia 10x10.
- `GameView` si limita alla gestione dei componenti visivi JavaFX senza calcolare esiti o stati di gioco.

### Open/Closed Principle (OCP)
L'architettura è aperta alle estensioni ma chiusa alle modifiche:
- L'aggiunta di una nuova tipologia di nemico non richiede modifiche alle classi `Enemy`, `GridMap` o `BattleController`. È sufficiente aggiungere una costante all'enum `EnemyType` specificando nome, HP, attacco, cooldown e risorse grafiche.

### Liskov Substitution Principle (LSP)
- Le classi `Hero` ed `Enemy` derivano dalla classe astratta `Character`. Entrambe possono essere utilizzate in modo polimorfico in tutti i contesti che richiedono un'entità dotata di gestione della salute e calcolo del danno.

### Interface Segregation & Encapsulation
- **Copie Difensive**: La classe `GridMap` non espone mai la matrice interna originale. Il metodo di accesso restituisce una copia difensiva della griglia per impedire che classi esterne modifichino lo stato della mappa senza passare dai metodi di movimento validati.
- **Disaccoppiamento tramite Callback**: L'uso di tipi funzionali (`Consumer<String>`, `Runnable`, `BiConsumer`) per la gestione degli eventi elimina ogni dipendenza diretta tra la View e il Controller.

### Design Pattern Utilizzati
- **Model-View-Controller (MVC)**: Pattern architetturale primario.
- **Data Transfer Object (DTO)**: La classe `SaveData` viene usata per trasferire i dati di gioco allo strato di persistenza JSON.
- **Observer / Callback Pattern**: Implementato tramite l'associazione di listener lambda (`setOnMoveListener`, `setOnPlayAgainListener`, ecc.) tra View e Controller.
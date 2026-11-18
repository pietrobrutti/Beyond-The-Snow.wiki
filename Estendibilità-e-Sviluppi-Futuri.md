# Estendibilità e Sviluppi Futuri

La progettazione dell'applicazione è stata guidata dall'obiettivo di garantire la massima flessibilità, facilitando sia l'integrazione di nuove funzionalità sia il futuro porting su piattaforme diverse.

---

## 1. Meccanismi di Estendibilità del Codice

### Introduzione di Nuovi Elementi sulla Mappa
Grazie all'uso dell'enum `EnemyType`, l'aggiunta di una nuova tipologia di nemico non richiede modifiche alla classe `Enemy` o alla logica di combattimento:
- È sufficiente aggiungere una nuova voce all'enumeratore specificando nome, punti vita base, forza d'attacco, tempo di cooldown, percorso dell'immagine e colore dell'effetto visivo (glow).
- È necessario aggiungere il nuovo tipo di nemico anche nell'enumeratore `CellType` che tiene conto di tutti i tipi che una cella può assumere.

### Espansione della Mappa e Nuovi Oggetti Interattivi
La matrice di gioco in `GridMap` è disaccoppiata dalla visualizzazione grafica in `GameView`. Ciò rende immediata l'introduzione di nuovi tipi di caselle (es. Casse del tesoro, Pozioni di cura, Trappole, Monete):
- È sufficiente estendere l'enum `CellType` e aggiungere la relativa gestione della collisione nel metodo di controllo dei movimenti all'interno del `GameController`.

---

## 2. Portabilità su Altre Piattaforme

Il progetto rispetta i requisiti di estendibilità multi-dispositivo grazie alla rigida separazione architetturale MVC:

- **Model Agnostico**: Il pacchetto Model (con classi come `Player`, `ScoreManager`, `GridMap`) non ha alcuna dipendenza dalle librerie grafiche JavaFX. Può essere riutilizzato senza alcuna modifica in:
  - Un'applicazione Web.
  - Un'applicazione Mobile Android.
  - Un'applicazione a riga di comando (CLI) per testing rapido.
- **Sostituzione dello strato View**: Poiché la View comunica con il Controller esclusivamente tramite callback/listener, l'interfaccia JavaFX può essere sostituita da un'altra tecnologia di frontend lasciando inalterata la logica dei controllori e delle entità.

---

## 3. Sviluppi Futuri e Release Successive

Per le versioni successive dell'applicativo sono state individuate le seguenti evoluzioni naturali:

- **Sistema di Inventario e Oggetti**: Implementazione di classi dedicate per consentire all'Eroe di raccogliere equipaggiamenti, armi o consumabili dalla mappa.
- **Mappe Dinamiche e Livelli Progressivi**: Generazione di mappe con dimensioni variabili e ostacoli avanzati prima di raggiungere l'obiettivo finale.
- **Persistenza Avanzata**: Estensione dello `ScoreManager` per supportare il salvataggio dei punteggi su database relazionali locali o remoti.
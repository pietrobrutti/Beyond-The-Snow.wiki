# Estendibilità e Sviluppi Futuri

La progettazione dell'applicazione è stata guidata dall'obiettivo di garantire la massima flessibilità, facilitando sia l'integrazione di nuove funzionalità legate all'ambientazione di Niflheim sia la portabilità del codice.

---

## 1. Meccanismi di Estendibilità del Codice

### Introduzione di Nuovi Elementi e Nemici sulla Mappa
Grazie alla modularità del package `model` e in particolare della griglia:
- L'aggiunta di nuove tipologie di caselle o ostacoli sfrutta l'enumeratore `CellType`, consentendo di definire nuovi elementi interattivi (es. trappole di ghiaccio, sorgenti termali, cristalli magici) in modo estendibile e senza alterare la struttura del motore di gioco (`GameEngine`).
- La gestione delle coordinate tramite la classe `Position` e della mappa bidimensionale tramite `GridMap` permette di inserire entità dinamiche in modo scalabile.

### Disaccoppiamento tra Logica e Interfaccia
La separazione netta tra il package `model` (che gestisce lo stato di `Player` e le regole di sopravvivenza al gelo) e il package `view` (con le schermate JavaFX come `BattleView`, `GameView`, `MainMenuView`) garantisce che qualsiasi modifica alla grafica o ai layout non impatti le logiche di dominio.

---

## 2. Portabilità su Altre Piattaforme

Il progetto rispetta i requisiti di estendibilità multi-dispositivo grazie all'architettura adottata:
- **Model Indipendente**: Le classi di dominio (`GameEngine`, `Player`, `ScoreManager`) sono completamente disaccoppiate dalle librerie grafiche JavaFX. Questo consente non solo il potenziale riutilizzo della logica di gioco su differenti piattaforme (es. client a riga di comando o applicazioni mobile/Web), ma anche l'esecuzione di **test automatici (es. JUnit)** sulla logica di dominio senza la necessità di avviare l'interfaccia grafica.
- **Gestione degli Eventi e Controller**: Il coordinamento centralizzato in `GameController` permette di gestire i flussi di schermata e gli input utente in modo modulare, facilitando l'eventuale porting o la riscrittura dello strato di presentazione.

---

## 3. Sviluppi Futuri e Release Successive

Per le versioni successive di *Beyond the Snow: Niflheim* sono state individuate le seguenti evoluzioni naturali:
- **Potenziamento del Sistema di Sopravvivenza**: Introduzione di nuove statistiche o consumabili per la gestione avanzata della resistenza al freddo estremo dell'Eroe.
- **Mappe Dinamiche Avanzate**: Implementazione di generatori procedurali con livelli di difficoltà crescenti e biomi multipli all'interno della griglia di gioco.
- **Persistenza Evoluta**: Estensione di `ScoreManager` per supportare database relazionali locali o la sincronizzazione online dei punteggi e delle classifiche.
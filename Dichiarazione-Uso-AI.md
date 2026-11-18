# Dichiarazione Uso AI

In conformità con i requisiti di trasparenza stabiliti per la valutazione del progetto, la seguente pagina documenta nel dettaglio l'impiego degli strumenti di Intelligenza Artificiale adottati durante le fasi di studio, progettazione, sviluppo e debugging dell'applicazione.

---

## 1. Strumenti Utilizzati e Ambiti di Applicazione

### ChatGPT (OpenAI)
- **Supporto Teorico e Concettuale**: Utilizzato come risorsa di affiancamento per approfondire la corretta applicazione del pattern MVC (Model-View-Controller), le best practice di disaccoppiamento dei componenti, la separazione tra View e Controller tramite listener/callback e la gestione degli eventi asincroni in ambiente JavaFX.
- **Generazione Asset Grafici**: Impiegato per la creazione delle risorse visive del gioco, tra cui gli sfondi della griglia e le illustrazioni dei personaggi (Eroe, Goblin, Gigante, Strega, Mago, Drago).

### GitHub Copilot (GitHub/OpenAI)
- **Autocompletamento del Codice**: Utilizzato all'interno dell'IDE per velocizzare la stesura di blocchi di codice ripetitivi (getter, setter, costruttori e strutture dati di base).
- **Efficienza di Sviluppo**: Impiegato per ridurre il boilerplate code, consentendo di focalizzare l'attenzione sulla logica architetturale e sull'applicazione dei principi SOLID.

### Gemini (Google)
- **Debug e Gestione Errori**: Utilizzato per analizzare stack trace e chiarire eccezioni di compilazione/runtime (gestione degli import del package `it.unicam.cs.mpgc.rpg130663.beyondthesnow`, configurazione dei moduli JavaFX e dipendenze, risoluzione dei path degli asset).
- **Revisione Architetturale e Refactoring**: Consultato per validare la separazione delle responsabilità tra Model, View e Controller, implementare copie difensive in `GridMap` e l'impostazione della persistenza dei dati (JSON).
- **Bozze Algoritmiche**: Impiegato per confrontarsi sulla stesura iniziale della logica di gioco, sulla gestione delle collisioni e sulla logica di lettura/scrittura su file JSON (`ScoreManager`).

---

## 2. Dichiarazione di Responsabilità e Controllo Umano

L'Intelligenza Artificiale è stata impiegata esclusivamente con funzione di supporto, affiancamento e ottimizzazione del flusso di lavoro.

- **Analisi Critica**: Nessun blocco di codice generato dagli strumenti di AI è stato integrato acriticamente. Ogni soluzione suggerita è stata analizzata, compresa e revisionata nei dettagli.
- **Test e Integrazione**: Il codice è stato testato, modificato e adattato manualmente dall'autore del progetto per garantire la piena aderenza alle specifiche del corso (struttura del package, vincoli MVC, conformità ai principi di progettazione software).
- **Titolarità del Progetto**: La comprensione profonda della logica di dominio, dell'architettura e delle scelte implementative rimane interamente in capo all'autore del progetto.
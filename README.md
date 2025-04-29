# CCAI Mini Project 1 – Instagram Post Generator

> **Progetto universitario per il corso CCAI – Cognitive Computing Artificial Intelligence**

## Overview

Questo progetto realizza un sistema agentico basato su grafo per assistere l’utente nella creazione, revisione e pianificazione di post Instagram. Il sistema sfrutta fonti affidabili e tecniche di AI generativa, adattandosi automaticamente alla lingua dell’utente e integrando analisi di trend, ricerca fonti, generazione e revisione automatica dei contenuti.

---
## 🧩 Sfide affrontate
1. **Routing intelligente tra strumenti di ricerca**  
   Una delle principali difficoltà è stata definire una logica robusta per decidere se usare `Tavily` o `Wikipedia`, combinando interpretazione semantica (es. se il topic è storico o emergente) con indicatori dinamici come `interest_score` e `spike_score` da Google Trends.

2. **Interazione flessibile human-in-the-loop nella pianificazione**  
   È stato necessario progettare una gestione fluida del feedback utente nella pianificazione dei post futuri. Il sistema doveva supportare non solo accettazioni o rifiuti totali, ma anche rifiuti parziali (es. “cambia solo il secondo topic”) o richieste di modifica nella logica della sequenza (da cronologica a tecnica, ecc.).

3. **Parallelizzazione del filtro articoli per migliori prestazioni**  
   Il filtraggio degli articoli per accuratezza e qualità era inizialmente sequenziale e lento. È stata introdotta la parallelizzazione (es. tramite `Send` e `ToolNode`) per ridurre la latenza e migliorare l’esperienza utente.
---

## Architettura e Tecnologie

- **Python 3.13**
- **LangGraph**: orchestrazione agentica tramite grafo di stato
- **LangChain & LangChain OpenAI**: orchestrazione LLM e strumenti
- **OpenAI GPT-4o-mini**: generazione, comprensione, routing, validazione
- **Tavily API**: ricerca web aggiornata
- **Wikipedia API**: ricerca enciclopedica
- **Google Trends (pytrends)**: analisi popolarità topic
- **SQLite**: persistenza memoria utente e checkpoint
- **Langfuse**: tracciamento e osservabilità
- **Jupyter Notebook**: sviluppo e test interattivo

---

## Funzionalità Dettagliate

### 1. **Gestione Input e Lingua**

- Riconoscimento automatico della lingua utente (ISO 639-1).
- Tutte le risposte e i topic sono generati nella lingua dell’utente.
- Il sistema gestisce input multilingua (italiano, inglese, francese, ecc.).

### 2. **Router Intelligente**

- Analizza l’intento dell’utente:
  - Topic fornito esplicitamente
  - Richiesta di suggerimenti
  - Richiesta di programmazione post
  - Richiesta di visualizzazione post programmati
- Estrae il topic in modo sintetico.

### 3. **Proposta e Validazione Topic**

- Suggerisce 3 topic originali, evitando ripetizioni e topic già rifiutati/usati.
- L’utente può accettare o rifiutare i topic proposti.
- Se rifiutati, vengono proposti nuovi topic, aggiornando la lista dei rifiutati.

### 4. **Analisi Trend**

- Decide se analizzare la popolarità del topic tramite Google Trends.
- Calcola due metriche:
  - **interest_score**: popolarità media annuale (0-100)
  - **spike_score**: incremento recente di interesse
- Queste metriche influenzano la scelta della fonte (Wikipedia vs Tavily).

### 5. **Ricerca Fonti (Search Router)**

- Sceglie tra:
  - **Wikipedia**: per argomenti storici/classici/definizioni
  - **Tavily**: per news, trend, eventi recenti, tecnologie emergenti
- La scelta è guidata sia da semantica che da trend score.

### 6. **Filtro Qualità Articoli**

- Ogni articolo trovato viene valutato su, viene utilizzata il workflow parallelizzation per avere una maggiore rapidità d'esecuzione valutando per ogni post:
  - Accuratezza
  - Qualità e coinvolgimento
  - Rilevanza per il topic
  - Affidabilità della fonte (se URL presente)
- Solo articoli con punteggio alto vengono selezionati.

### 7. **Generazione Post**

- Genera un post originale, strutturato per Instagram:
  - Titolo accattivante (max 15 parole)
  - Introduzione breve
  - Contenuto suddiviso in paragrafi/punti chiave
  - Chiusura con call to action
- Il testo è sempre nella lingua dell’utente.

### 8. **Critica e Revisione**

- Il post viene criticato da un “assistente critico”, viene usata infatti la tecnica della self reflection:
  - Analisi di accuratezza, qualità, engagement, coerenza linguistica
  - Suggerimenti numerati e concreti per migliorare il testo
- Il sistema applica le revisioni in modo mirato, senza riscrivere tutto.

### 9. **Review e Feedback Utente**

- L’utente può approvare o chiedere ulteriori revisioni, motivando il feedback.
- Il ciclo revisione-feedback continua finché il post non è approvato.

### 10. **Pubblicazione e Memoria**

- I post approvati vengono salvati nella memoria utente (SQLite).
- Vengono tracciati topic già usati, post pubblicati, e fonti utilizzate.

### 11. **Pianificazione Post Futuri**

- L’utente può chiedere una programmazione di post.
- Il sistema propone una sequenza logica di 3 topic, con giustificazione.
- L’utente può accettare o rifiutare la pianificazione, parzialmente o totalmente e cambiare la tipologia di pianificazione (logica/cronologica)

### 12. **Visualizzazione Post Programmati**

- L’utente può chiedere la lista dei post già programmati.

### 13. **Reset Stato**

- Funzione di reset per test e sviluppo: cancella stato del grafo e memoria utente.

---

## Logica del Grafo (Nodi Principali)

- **input**: rileva lingua e acquisisce messaggio utente
- **router**: decide percorso (topic, suggerimento, pianificazione, ecc.)
- **propose_topics**: suggerisce topic originali
- **user_validation**: gestisce feedback utente sui topic
- **analyze_trend**: decide se analizzare popolarità topic
- **trend_tool_node**: esegue Google Trends analysis
- **search_router**: sceglie tra Wikipedia e Tavily
- **search_tools_node**: esegue ricerca fonti
- **filter**: valuta qualità articoli
- **draft_article**: genera il post
- **critic**: fornisce feedback strutturato
- **revision**: applica correzioni
- **review**: gestisce feedback utente sul post
- **publish**: salva post e aggiorna memoria
- **propose_posts**: propone sequenza di topic per programmazione
- **confirm_post_plan**: chiede conferma sulla programmazione
- **save_planned_posts**: salva la programmazione
- **show_planned_posts**: mostra i post programmati

---

## Esempi di Casi d’Uso

- **Chiedo di creare una programmazione**

  > “Puoi programmare i prossimi post?”
  > → Nodo `propose_posts` + `confirm_post_plan`: propone una sequenza logica di topic, chiede conferma e salva.
  >
- **Chiedo se ha una programmazione per me**

  > “Ho dei post programmati per la prossima settimana?”
  > → Nodo `show_planned_posts`: mostra la lista dei post pianificati.
  >
- **Chiedo dato un topic generico, i primi li rifiuto, gli altri li accetto**

  > “Suggeriscimi dei topic interessanti sull’intelligenza artificiale.”
  > → Nodo `propose_topics` + `user_validation`: l’utente può rifiutare/accettare topic, il ciclo si ripete finché non viene scelto un topic.
  > Inizia il processo di revisione
- **Do un topic da cercare su Wikipedia**

  > “Scrivi un articolo sulla storia delle reti neurali.”
  > → Nodo `search_router`: riconosce il carattere enciclopedico e usa Wikipedia.
  > Inizia il processo di revisione
- **Do un topic da cercare su Tavily**

  > “Scrivi un articolo su AutoSAM di Meta, cercando su internet.”
  > → Nodo `search_router`: rileva che il topic è recente/trending e usa Tavily.
  > Inizia il processo di revisione
- **Do un articolo**

  > L’utente fornisce direttamente un testo/articolo.
  > → Il sistema valuta se è già un post completo o se necessita di revisione/feedback.
  > Inizia il processo di revisione

---

## Visualizzazione Grafo

Il notebook genera automaticamente la visualizzazione del grafo agentico tramite diagramma Mermaid o PNG, mostrando tutti i nodi e le transizioni condizionali.
**Esempio output:**
![Graph visualization](graph.jpeg)

## Esecuzione

1. Clonare il repository e installare i requirements (`pip install ...`).
2. Inserire le API key in `api_keys.py`.
3. Avviare il notebook `ProjectCCAI.ipynb` ed eseguire le celle.
4. Interagire tramite input utente o comandi di esempio.

---
## 🚀 Sviluppi futuri
- **Pubblicazione automatica dopo approvazione**: L’agente potrebbe essere esteso per pubblicare automaticamente il post una volta approvato dall’utente.
- **Personalizzazione in base al profilo utente**: Integrare un modello delle preferenze dell’utente (es. stile, lunghezza, tono preferito) per adattare il contenuto generato.
- **Supporto a contenuti multimediali**: Permettere all’agente di suggerire immagini, grafici o media rilevanti da accompagnare al post.
- **Pianificazione e notifiche automatiche**: Integrare un sistema di calendario o notifiche per suggerire orari ottimali di pubblicazione e ricordare all’utente i post pianificati.
---

**Progetto sviluppato per il corso CCAI – Cognitive Computing Artificial Intelligence**

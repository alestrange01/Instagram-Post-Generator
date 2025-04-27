# CCAI Mini Project 1 – Instagram Post Generator

> **Progetto universitario per il corso CCAI – Cognitive Computing Artificial Intelligence**

## Overview

Questo progetto realizza un sistema agentico basato su grafo per assistere l’utente nella creazione, revisione e pianificazione di post Instagram. Il sistema sfrutta fonti affidabili e tecniche di AI generativa, adattandosi automaticamente alla lingua dell’utente e integrando analisi di trend, ricerca fonti, generazione e revisione automatica dei contenuti.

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

## Funzionalità Principali

1. **Gestione Input Multilingua**: Riconoscimento automatico della lingua (ISO 639-1) e generazione risposte nella lingua dell’utente.
2. **Router Intelligente**: Analisi intento utente (topic, suggerimenti, pianificazione, visualizzazione post).
3. **Proposta e Validazione Topic**: Suggerimento di 3 topic originali, evitando ripetizioni; gestione feedback utente.
4. **Analisi Trend**: Valutazione popolarità topic tramite Google Trends (interest_score, spike_score).
5. **Ricerca Fonti**: Scelta automatica tra Wikipedia (argomenti storici/classici) e Tavily (news, trend, eventi recenti).
6. **Filtro Qualità Articoli**: Valutazione automatica di accuratezza, qualità, rilevanza e affidabilità delle fonti, sfruttando il workflow "parallellizzazione".
7. **Generazione Post Instagram**: Struttura con titolo, introduzione, paragrafi/punti chiave, call to action.
8. **Critica e Revisione**: Self-reflection automatica con suggerimenti numerati e revisione mirata.
9. **Review e Feedback Utente**: Ciclo revisione-feedback fino ad approvazione.
10. **Pubblicazione e Memoria**: Salvataggio post approvati in SQLite, tracciamento topic e fonti.
11. **Pianificazione Post Futuri**: Proposta e conferma di sequenze logiche di topic.
12. **Visualizzazione Post Programmati**: Elenco dei post pianificati.
13. **Reset Stato**: Funzione di reset per test e sviluppo.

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

- **Creazione programmazione**:“Puoi programmare i prossimi post?”→ Nodo `propose_posts` + `confirm_post_plan`: propone una sequenza logica di topic, chiede conferma e salva.
- **Visualizzazione programmazione**:“Ho dei post programmati per la prossima settimana?”→ Nodo `show_planned_posts`: mostra la lista dei post pianificati.
- **Suggerimento topic**:“Suggeriscimi dei topic interessanti sull’intelligenza artificiale.”→ Nodo `propose_topics` + `user_validation`: ciclo di proposta/accettazione topic.
- **Articolo da Wikipedia**:“Scrivi un articolo sulla storia delle reti neurali.”→ Nodo `search_router`: usa Wikipedia, inizia il processo di `user_validation`.
- **Articolo da Tavily**:“Scrivi un articolo su AutoSAM di Meta, cercando su internet.”→ Nodo `search_router`: usa Tavily, inizia il processo di `user_validation`.
- **Revisione articolo fornito**:
  L’utente fornisce un testo/articolo.
  → Il sistema valuta se è già un post completo o necessita revisione/feedback, inizia il processo di `user_validation`.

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

**Progetto sviluppato per il corso CCAI – Cognitive Computing Artificial Intelligence**

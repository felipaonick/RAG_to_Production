# 📘 Lezione 1 — Introduzione a Retrieval-Augmented Generation (RAG)

## 🎯 Obiettivi della Lezione

* Comprendere cos'è RAG e perché è una tecnica fondamentale nei sistemi LLM-based.
* Apprendere i benefici e le applicazioni reali di RAG in contesti enterprise e startup.
* Intuire la direzione evolutiva dei sistemi RAG: agentic RAG, modelli multimodali, long-context models.
* Conoscere il docente e la visione del corso.

---

## 🧠 Cos'è RAG?

> **RAG** (Retrieval-Augmented Generation) è una tecnica per aumentare la qualità e accuratezza delle risposte di un LLM, fornendogli accesso a dati esterni non presenti nel training.

* Gli LLM tradizionali sono addestrati su dati pubblici (es. internet), quindi:

  * Non possono rispondere accuratamente su **dati proprietari** (es. documenti aziendali).
* RAG colma questa lacuna permettendo al modello di **accedere a informazioni aggiuntive al momento dell’inferenza**, come documenti PDF, slide, knowledge base aziendali.

> *Esempio*: quando ChatGPT o Gemini ti dicono "sto cercando sul web", stanno usando un sistema RAG per accedere a informazioni aggiornate e pertinenti.

---

## 🧑‍🏫 Il Docente

**Zain Hassan**

* AI Engineer e Ricercatore.
* Ex Weaviate (database vettoriale per RAG) e ZigenAI (LLM services).
* Esperto di:

  * Design system RAG
  * Ottimizzazione retrieval
  * Chunking, prompt engineering, e tuning

---

## 🧱 Architettura RAG – Overview

### 🔄 Principio chiave:

> “Abbinare i sistemi di ricerca classici con le capacità di ragionamento dei LLM.”

### Componenti fondamentali:

1. **Retriever**: sistema IR che recupera i documenti rilevanti.
2. **Prompt Augmenter**: inietta i documenti nel prompt.
3. **LLM**: risponde usando contesto + ragionamento.

---

## 🔧 Cosa imparerai nel corso

### 🔬 Teoria + Pratica:

* Fondamenti di **search (IR)** e **LLM**.
* Design di sistemi RAG **ad alte prestazioni**.
* Come:

  * **Pre-elaborare e strutturare i dati** per RAG.
  * **Progettare prompt efficaci**.
  * **Monitorare ed evolvere il sistema** con dati reali degli utenti.

### 🧪 Tecniche avanzate che verranno trattate:

* 📐 **Hyperparameter tuning** (chunk size, num docs, context window)
* 🧱 **Long-context models** (es. Claude, GPT‑4o, Gemini 1.5)
* 🕵️‍♂️ **Multimodal retrieval**
* 🧑‍💻 **Agentic RAG**: sistemi che decidono autonomamente **cosa e quando** recuperare
* 🔁 **Multi-step agentic workflows** con RAG come **componente interno** a pipeline più complesse

---

## 🌍 Applicazioni reali di RAG

### 🚀 In enterprise:

* Customer support automatizzato
* Accesso a policy interne
* Analisi documentale (es. contratti, normative)

### 🩺 In startup:

* Tutor AI per l’educazione
* Risposte mediche su database clinici
* FAQ e knowledge base aziendali

---

## 📈 Evoluzione recente dei sistemi RAG

| Anno            | Miglioramenti                                                    |
| --------------- | ---------------------------------------------------------------- |
| +1 anno fa      | LLM con contesti limitati, necessità di chunk piccoli            |
| Oggi            | Input window più grandi → meno necessità di comprimere           |
| Oggi            | Miglior grounding → meno allucinazioni                           |
| Oggi            | LLM capaci di ragionamento multi-hop                             |
| Presente/Futuro | Sistemi **agentici** con retriever autonomo, ricorsivo, adattivo |

---

## 🦾 Agentic RAG – Nuova Frontiera

### Prima:

* Ingegneri umani scrivevano le regole per il retrieval (es. chunking, selezione documenti).

### Ora:

* **Agenti AI** decidono:

  * Se effettuare un'altra ricerca
  * Quali keyword usare
  * Quale database interrogare
  * Se ripetere la retrieval

> *“Il sistema può correggersi da solo se sbaglia e cambiare strategia”*

---

## 🧠 Mentalità progettuale per RAG

* **Non esiste un’unica RAG pipeline**.
* Ogni caso d’uso richiede:

  * ⚖️ Scelte progettuali → influenzano qualità, velocità, costi.
  * 🎯 Trade-off tra **precisione, costo computazionale, latenza**.
  * 💬 Prompt design e document pre-processing specifico.

---

## 🎁 Conclusione Lezione 1

* RAG è una delle applicazioni più utili e diffuse di GenAI.
* Le sue capacità crescono con i modelli LLM.
* Questo corso ti guiderà da zero fino a sistemi avanzati, scalabili e agentici.
* Fornisce skill **fondamentali** per costruire applicazioni GenAI **realistiche e affidabili**.

---

## ▶️ Prossima Lezione:

**"Panoramica architetturale di un sistema RAG"**
👉 Sarà illustrata la mappa mentale di tutti i componenti da mettere insieme per costruire un sistema RAG efficace.


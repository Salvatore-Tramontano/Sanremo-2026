# 🎤 Sanremo 2026: Dashboard Analitica Autori e Autrici

Questa dashboard è uno strumento interattivo progettato per esplorare le reti di collaborazione dietro i brani di **Sanremo 2026**. L'obiettivo è mappare graficamente chi ha scritto i brani, evidenziando le connessioni tra artisti e la distribuzione di genere tra le firme del Festival.

---

## 🧐 Cos'è
Il progetto trasforma la lista degli autori in un **grafo relazionale**. 
* **Nodi**: Rappresentano un autore/autrice o una canzone.
* **Archi (Collegamenti)**: Rappresentano le collaborazioni creative.

Questo sistema permette di individuare a colpo d'occhio gli **"hub" della scrittura** (autori che firmano più brani) e come sono composti i team creativi.

---

## 🛠 Come funziona
L'interfaccia è divisa in due aree principali funzionali:

### 1. Il Grafo (Area Destra)
* **Legenda Colori**: I nodi **ottanio** rappresentano gli autori, quelli **viola** le autrici. I quadrati grigi indicano le canzoni.
* **Interazione**: È possibile trascinare i nodi, zoomare e cliccare su un elemento per evidenziarlo. Passando il mouse sopra un nodo, appare un **tooltip** con i dettagli dei brani o del team di scrittura.
* **Filtri**: Un menu dedicato permette di isolare gli **Hub** (autori con ≥ 2 brani in gara), riducendo il rumore visivo per focalizzarsi sui protagonisti principali.

### 2. Pannello Analitico (Area Sinistra)
* **Distribuzione di Genere**: Un grafico a torta mostra la percentuale di uomini e donne tra gli autori. Cliccando sulle fette del grafico, il grafo si illumina per mostrare solo i nodi del genere selezionato.
* **Classifiche**: Due liste ordinate permettono di individuare rapidamente gli autori più prolifici e le canzoni con il team di scrittura più numeroso. Cliccando su un nome, la visualizzazione si sposta automaticamente sul nodo corrispondente.

---

## 📈 Perché è interessante
Oltre alla curiosità statistica, questa dashboard offre uno sguardo critico su:
1.  **Il Gender Gap**: Visualizza immediatamente la sproporzione numerica tra firme maschili e femminili nell'industria discografica italiana.
2.  **La Ricorsività**: Identifica i professionisti "dietro le quinte" che definiscono il suono del Festival, lavorando spesso su più brani contemporaneamente.

---

## 💻 Note tecniche
Il progetto è sviluppato come un'unica pagina HTML statica che utilizza:
* **[Vis-Network](https://visjs.github.io/vis-network/docs/network/)**: Per la gestione e la fisica del grafo.
* **[Chart.js](https://www.chartjs.org/)**: Per la visualizzazione delle statistiche circolari.
* **[Tailwind CSS](https://tailwindcss.com/)**: Per un'interfaccia utente moderna e reattiva.

---
_Dati aggiornati in base alle comunicazioni ufficiali degli autori di Sanremo 2026._

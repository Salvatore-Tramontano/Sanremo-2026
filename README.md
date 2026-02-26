Sanremo 2026: Dashboard Analitica Autori e Autrici
Questa dashboard è uno strumento interattivo progettato per esplorare le reti di collaborazione dietro i brani di Sanremo 2026. L'obiettivo è mappare chi ha scritto cosa, evidenziando le connessioni tra artisti e, soprattutto, la distribuzione di genere tra le firme del Festival.

Cos'è
Il progetto trasforma la lista degli autori in un grafo relazionale. Ogni nodo rappresenta un autore/autrice o una canzone; i collegamenti (archi) mostrano le collaborazioni. Questo permette di vedere a colpo d'occhio quali sono i "hub" della scrittura (autori che firmano più brani) e come sono composti i team creativi.

Come funziona
L'interfaccia è divisa in due aree principali:

Il Grafo (Destra):

Nodi Colorati: I nodi ottanio rappresentano gli autori, quelli viola le autrici. I quadrati grigi sono le canzoni.

Interazione: Puoi trascinare i nodi, zoomare e cliccare su un elemento per evidenziarlo. Passando il mouse sopra un nodo, apparirà un tooltip con il dettaglio dei brani o del team di scrittura.

Filtri: In alto a destra è possibile filtrare la visualizzazione per mostrare solo gli "Hub" (chi ha scritto almeno 2 brani), pulendo il rumore visivo e focalizzandosi sui protagonisti principali.

Pannello Analitico (Sinistra):

Distribuzione di Genere: Un grafico a torta mostra la percentuale di uomini e donne tra gli autori. Cliccando sulle fette del grafico, il grafo principale si illuminerà per mostrare solo i nodi del genere selezionato.

Classifiche: Due liste ordinate permettono di individuare rapidamente gli autori più prolifici e le canzoni con il team di scrittura più numeroso. Cliccando su un nome in lista, il grafo si sposterà automaticamente su quel nodo.

Perché è interessante
Oltre alla curiosità statistica, questa dashboard offre uno sguardo critico su due aspetti del Festival:

Il Gender Gap: Visualizza in modo immediato la sproporzione numerica tra firme maschili e femminili nell'industria discografica italiana.

La Ricorsività: Identifica i professionisti "dietro le quinte" che definiscono il suono del Festival, spesso lavorando su più brani apparentemente distanti tra loro.

Note tecniche
Il progetto è un'unica pagina HTML statica che utilizza:

Vis-Network per la gestione del grafo fisico.

Chart.js per le statistiche circolari.

Tailwind CSS per l'interfaccia utente.

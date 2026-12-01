# Rubrica di valutazione GitHub

Questa rubrica viene utilizzata nella valutazione del tuo lavoro in laboratorio. Valuta il processo di sviluppo attraverso le evidenze presenti nella repository: commit, diff, branch, push, merge, Pull Request, issue e cronologia.

La quantità di commit o di righe modificate non costituisce, da sola, un elemento di merito. Conta la coerenza tra obiettivo dichiarato, modifiche effettive e percorso ricostruibile.

## Struttura della rubrica

| Ordine | Indicatore                                   | Peso | Applicabilità                                                                       |
| ------:| -------------------------------------------- | ----:| ----------------------------------------------------------------------------------- |
| 1      | Progressione e scomposizione del lavoro      | 25   | Sempre                                                                              |
| 2      | Coerenza e significatività degli avanzamenti | 20   | Sempre                                                                              |
| 3      | Organizzazione dello sviluppo                | 15   | Escludere se i branch non sono richiesti dalla consegna                             |
| 4      | Documentazione e motivazione delle scelte    | 20   | Sempre                                                                              |
| 5      | Integrazione e collaborazione                | 15   | Escludere nelle attività individuali se push/merge non hanno funzione collaborativa |
| 6      | Revisione e tracciabilità del processo       | 20   | Sempre                                                                              |

## Scala di lettura

- **Livello 1:** evidenza iniziale, assente o poco leggibile.
- **Livello 2:** evidenza parziale, irregolare o non sempre coerente.
- **Livello 3:** comportamento generalmente adeguato e riconoscibile.
- **Livello 4:** comportamento chiaro, intenzionale, coerente e proporzionato
  alla complessità del progetto.

## 1. Progressione e scomposizione del lavoro

**Descrizione indicatore:** valuta se lo sviluppo è organizzato in passaggi
significativi e riconoscibili. Il numero di commit non è un obiettivo in sé:
contano distribuzione, granularità e significatività.

| Livello | Descrittore                                                                                                                                                     |
| -------:| --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | La cronologia è dominata da uno o pochi caricamenti finali o da commit molto ampi; non emergono passaggi intermedi riconoscibili.                               |
| 2       | Sono presenti alcuni passaggi intermedi, ma lo sviluppo è irregolare o la scomposizione del lavoro è solo parziale.                                             |
| 3       | I commit corrispondono generalmente a step logici e permettono di riconoscere una progressione del lavoro.                                                      |
| 4       | Lo sviluppo è articolato in micro-obiettivi coerenti; la cronologia mostra una progressione chiara, intenzionale e proporzionata alla complessità del progetto. |

## 2. Coerenza e significatività degli avanzamenti

**Descrizione indicatore:** valuta se i commit rappresentano avanzamenti
riconoscibili e coerenti tra l'obiettivo dichiarato e le modifiche effettivamente
introdotte. Si osservano messaggio del commit, file coinvolti, ampiezza delle
modifiche e diff. Quantità di commit e righe modificate non costituiscono di
per sé elementi di merito.

| Livello | Descrittore                                                                                                                                                                                                                                                                         |
| -------:| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | I commit contengono modifiche ampie, eterogenee o difficili da ricondurre all'obiettivo dichiarato; messaggi e modifiche risultano spesso poco coerenti.                                                                                                                            |
| 2       | Alcuni commit rappresentano avanzamenti riconoscibili, ma altri accorpano modifiche diverse o presentano una relazione poco chiara tra quanto dichiarato e quanto modificato.                                                                                                       |
| 3       | I commit corrispondono generalmente ad avanzamenti riconoscibili; messaggio, file coinvolti e ampiezza delle modifiche risultano coerenti con l'obiettivo dichiarato.                                                                                                               |
| 4       | I commit rappresentano unità di avanzamento chiare, intenzionali e proporzionate: messaggio, file modificati, ampiezza e contenuto delle modifiche permettono di comprendere con precisione l'evoluzione del lavoro. Eventuali modifiche particolarmente estese risultano motivate. |

## 3. Organizzazione dello sviluppo

**Descrizione indicatore:** valuta la capacità di separare funzionalità, fix o
fasi di lavoro quando la complessità del progetto lo richiede. L'indicatore va
escluso se i branch non sono richiesti dalla consegna.

| Livello | Descrittore                                                                                                                                           |
| -------:| ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | Quando richiesto, tutto lo sviluppo avviene su main/master con modifiche eterogenee e difficili da isolare.                                           |
| 2       | I branch sono usati in modo occasionale, poco coerente o con nomi poco significativi.                                                                 |
| 3       | I branch separano le principali funzionalità o fasi e sono generalmente ben gestiti.                                                                  |
| 4       | Branch e relativa integrazione rispecchiano chiaramente la scomposizione del progetto; nomi, finalità e ciclo di vita risultano coerenti e leggibili. |

## 4. Documentazione e motivazione delle scelte

**Descrizione indicatore:** valuta se i messaggi di commit rendono comprensibili
problema, scelta effettuata, soluzione e verifica.

| Livello | Descrittore                                                                                                                                                                                             |
| -------:| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | Messaggi vaghi o puramente descrittivi (fix, modifica, aggiornamento), che non permettono di comprendere il lavoro svolto.                                                                              |
| 2       | Il messaggio descrive cosa è stato fatto, ma chiarisce poco il problema, la motivazione o la verifica.                                                                                                  |
| 3       | Titolo e descrizione rendono comprensibili problema e soluzione, con un livello tecnico adeguato.                                                                                                       |
| 4       | Il commit funziona come breve diario tecnico: problema o domanda, soluzione, verifica, eventuali rischi o limiti e fonti utilizzate, compreso l'eventuale supporto di strumenti di IA quando rilevante. |

## 5. Integrazione e collaborazione

**Descrizione indicatore:** valuta l'affidabilità nel contribuire a un flusso di
lavoro condiviso. L'indicatore va escluso nelle attività individuali se
push/merge non hanno funzione collaborativa.

| Livello | Descrittore                                                                                                                                                                                                       |
| -------:| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | Push o merge compromettono frequentemente branch condivisi; integrazioni premature o conflitti sono gestiti senza attenzione al lavoro altrui.                                                                    |
| 2       | Il flusso condiviso è rispettato solo in parte; push e merge sono talvolta disordinati o poco coordinati.                                                                                                         |
| 3       | Push e merge avvengono generalmente su modifiche verificate e con una separazione sufficientemente chiara delle attività.                                                                                         |
| 4       | Lo studente integra in modo consapevole e riproducibile: protegge i branch condivisi, gestisce correttamente conflitti e merge e, quando previsto, usa PR, review e issue in modo funzionale alla collaborazione. |

## 6. Revisione e tracciabilità del processo

**Descrizione indicatore:** valuta se la cronologia permette di ricostruire non
solo cosa è stato prodotto, ma come la soluzione è stata corretta, raffinata e
migliorata.

| Livello | Descrittore                                                                                                                                                                                                                    |
| -------:| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1       | La cronologia è confusa o non consente di ricostruire il percorso; correzioni e cambiamenti appaiono opachi.                                                                                                                   |
| 2       | Il percorso è ricostruibile solo in parte; le correzioni sono visibili ma raramente motivate o collegate ai problemi incontrati.                                                                                               |
| 3       | La cronologia è chiara e permette di comprendere le principali revisioni, correzioni e miglioramenti.                                                                                                                          |
| 4       | La storia del repository racconta il processo passo-passo: problema o errore → analisi → revisione → verifica. Le modifiche successive mostrano capacità di apprendere dagli errori e migliorare consapevolmente la soluzione. |

## Calcolo manuale indicativo

Se si desidera trasformare la rubrica in un punteggio numerico, con i livelli
1–4 del modello attuale:

```text
media pesata = somma(livello assegnato × peso) / somma dei pesi applicabili
voto in decimi = media pesata / 4 × 10
```

Il calcolo è un supporto alla valutazione: il docente può considerare anche
qualità del prodotto, complessità della consegna e osservazioni dirette per la definizione del voto.

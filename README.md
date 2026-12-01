# Repository template per progetti didattici

Template utilizzabile per organizzare progetti scolastici con Git e GitHub.
L'obiettivo non è solo consegnare un prodotto funzionante, ma rendere leggibile
il percorso: obiettivi, tentativi, verifiche, correzioni e decisioni progettuali.

> Prima di usare questa repo, sostituisci il titolo e le sezioni tra parentesi
> quadre con le informazioni del progetto specifico.

## Obiettivo del progetto

Descrivi in poche righe il problema da risolvere, il prodotto atteso e il
contesto didattico.

- **Consegna:** [che cosa deve essere realizzato]
- **Tecnologie:** [linguaggi, framework, strumenti]
- **Autore/i:** [nome o gruppo]
- **Docente:** [nome]
- **Scadenza:** [data]

## Struttura della repository

```text
.
├── README.md
├── docs/
│   ├── BRANCH.md
│   ├── ESEMPIO_COMMIT.md
│   └── RUBRICA.md
└── src/
    └── .gitkeep
```

- **src/** contiene il codice sorgente e i materiali operativi del progetto.
- **docs/** contiene requisiti, diagrammi, decisioni, test, fonti e consegne.
- I file **.gitkeep** sono segnaposto convenzionali: permettono a Git di
  mantenere le cartelle anche quando sono ancora vuote.

## Prima di iniziare

1. Rinomina il progetto e completa la sezione **Obiettivo**.
2. Inserisci requisiti, consegna e criteri di successo in **docs/**.
3. Decidi con il docente se il progetto richiede branch oppure se è sufficiente
   lavorare su **main**.
4. Crea un issue per ogni domanda, bug o attività abbastanza grande da dover
   essere seguita nel tempo.

## Regole di lavoro

- Un commit rappresenta un avanzamento comprensibile, non un salvataggio
  casuale.
- Mantieni i commit piccoli e verificabili: compila, esegui o testa prima di
  consegnare un avanzamento significativo.
- Scrivi messaggi che spieghino problema, soluzione e verifica. Per il formato
  completo usa [l'esempio di commit](docs/ESEMPIO_COMMIT.md).
- Mantieni **main** stabile e consegnabile. Usa branch **feature/...** o
  **fix/...** quando il progetto è abbastanza articolato, si lavora in gruppo o
  il docente lo richiede. I criteri sono raccolti in
  [Motivi validi per usare i branch](docs/BRANCH.md).
- Fai push di codice leggibile e testato. Se devi conservare un lavoro
  incompleto, usa un branch personale **wip/...** e dichiaralo chiaramente.
- Usa i tag per indicare milestone o versioni valutabili, non per sostituire i
  commit.

## Workflow essenziale

Per un progetto breve e individuale:

```text
modifica → verifica → commit → push su main
```

Per un progetto complesso o di gruppo:

```text
main → feature/fix → verifica → push → Pull Request → merge su main
```

Il merge avviene quando la funzionalità è completa, verificata e descritta.
Per attività lunghe o gruppi numerosi si può introdurre anche un branch **dev**
di integrazione, ma non è obbligatorio.

## Evidenze utili per la valutazione

La cronologia della repository può rendere visibili:

- scomposizione del problema e progressione del lavoro;
- verifiche tecniche, test e correzioni;
- motivazione delle scelte progettuali;
- revisione e miglioramento incrementale;
- collaborazione, review e integrazione, quando previste.

La valutazione non misura il numero di commit o di branch in sé: considera la
qualità e la leggibilità delle evidenze in rapporto alla consegna.

## Documentazione del template

- [Rubrica di valutazione](docs/RUBRICA.md)
- [Esempio di commit](docs/ESEMPIO_COMMIT.md)
- [Motivi validi per usare i branch](docs/BRANCH.md)

## Checklist prima della consegna

- [ ] Il README descrive obiettivo, tecnologie e modalità di avvio.
- [ ] Il codice è in **src/** e la documentazione utile è in **docs/**.
- [ ] La cronologia racconta gli avanzamenti senza un unico commit finale.
- [ ] I commit importanti indicano che cosa è stato verificato.
- [ ] **main** contiene una versione funzionante e consegnabile.
- [ ] Sono presenti tag o issue se richiesti dal progetto.

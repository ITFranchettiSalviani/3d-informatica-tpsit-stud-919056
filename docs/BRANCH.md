# Motivi validi per usare i branch

Un branch è una linea di sviluppo separata. Serve a isolare un insieme coerente
di modifiche e a mantenere main stabile. Non è un obbligo rituale: in un
progetto breve e individuale si può lavorare direttamente su main se il
docente non richiede altro.

## Quando un branch è una scelta sensata

1. **Sviluppare una funzionalità senza destabilizzare main**: per esempio
   feature/import-csv o feature/api-status-json.
2. **Correggere un bug in modo isolato**: per esempio
   fix/nullpointer-ordine.
3. **Sperimentare un'alternativa tecnica**: si può confrontare l'esito con la
   soluzione attuale senza sovrascriverla.
4. **Lavorare in parallelo in un gruppo**: ciascuno sviluppa una parte e poi la
   integra con una Pull Request o un merge controllato.
5. **Chiedere una revisione mirata**: una Pull Request rende visibili diff,
   commenti, test e decisioni prima dell'integrazione.
6. **Rendere osservabile l'organizzazione del progetto**: nei lavori articolati
   il branch mostra come sono state gestite funzionalità, fix e integrazione.
7. **Conservare un lavoro temporaneamente incompleto**: usare un branch
   personale wip/..., mai il branch stabile condiviso.

## Quando non serve

- Un esercizio piccolo ha una sola funzionalità e pochi file.
- Il branch verrebbe creato solo per ogni singolo commit.
- Si vuole usare il branch come semplice backup: per quello esistono commit e
  push.
- Si stanno creando molti branch senza un obiettivo o senza prevederne la
  chiusura.

Creare branch senza una ragione aumenta la complessità e non dimostra da solo
una competenza maggiore. I tag sono più adatti per indicare versioni o
milestone; le issue sono più adatte per domande, bug e attività.

## Nomi consigliati

| Prefisso | Uso | Esempio |
| --- | --- | --- |
| feature/ | nuova funzionalità o step di consegna | feature/modello-ordine |
| fix/ | correzione di un bug | fix/validazione-email |
| refactor/ | riorganizzazione senza cambiare il requisito | refactor/separa-servizi |
| wip/ | lavoro incompleto temporaneo | wip/prototipo-dashboard |
| dev | integrazione intermedia di un progetto lungo o di gruppo | dev |

Usa nomi brevi, leggibili, in minuscolo e separati da trattini. main deve
rimanere la versione stabile e consegnabile; dev è opzionale e va introdotto
solo se aggiunge davvero un livello di integrazione utile.

## Workflow consigliato

~~~text
main
  └── feature/nome-funzionalita
        ├── commit piccoli e verificabili
        ├── push del branch
        └── Pull Request / review
              └── merge su main quando la funzionalità è completa
~~~

Esempio da terminale:

~~~bash
git switch main
git pull
git switch -c feature/nome-funzionalita
# modifica, verifica e crea commit
git push -u origin feature/nome-funzionalita
~~~

Prima del merge controlla che il progetto compili o si avvii, che i test
minimi passino e che non restino stampe o file di debug temporanei. Dopo il
merge il branch può essere eliminato se non serve più.

## Regola didattica

Il docente indica quando i branch sono richiesti. Se non lo sono, scegli il
workflow più semplice che mantenga una storia leggibile. Se invece il progetto
ha molte funzionalità, più persone o fasi di revisione, i branch diventano una
traccia utile dell'organizzazione del lavoro e della collaborazione.

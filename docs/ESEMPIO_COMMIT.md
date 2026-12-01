# Esempio di commit

Un buon commit è una tappa del lavoro che si può commentare, verificare e
capire anche a distanza di tempo. Il titolo deve essere breve; la descrizione
spiega il ragionamento.

## Modello pronto da copiare

~~~text
Come [formulare la domanda relativa al requisito o al problema]?

Problema: [che cosa non era possibile fare o che cosa non funzionava]
Soluzione: [che cosa è stato cambiato e perché questa soluzione funziona]
Test: [come è stata verificata la modifica]
Issue: Closes #[numero]                  # opzionale
Note / rischi: [limiti, impatti o TODO reali]
Fonti: [documentazione, issue, appunti o link utili]
~~~

Per un commit di correzione o perfezionamento non è necessario usare una
domanda nel titolo. Mantieni però una forma chiara e impersonale, per esempio
**Corretto il calcolo del totale** oppure **Aggiunta la validazione
dell'email**.

## Esempio completo

~~~text
Come inserire nuovi clienti evitando duplicati sull'email?

Problema: l'importazione aggiungeva una nuova riga anche quando l'email era già
presente nel foglio.

Soluzione: aggiunta la ricerca nella colonna Email; la riga viene accodata solo
quando l'indirizzo non è già presente.

Test: provati tre clienti, compreso il caso di un'email già registrata.
Issue: Closes #15
Note / rischi: il confronto è senza distinzione tra maiuscole e minuscole;
resta da decidere come gestire email non valide.
Fonti: documentazione gspread, appunti della lezione e specifica del progetto.
~~~

## Esempio di commit successivo

~~~text
Corretto il controllo delle email vuote

Problema: una riga con email vuota poteva superare il controllo duplicati.
Soluzione: aggiunta la validazione prima della ricerca nel foglio.
Test: verificati email valida, email vuota e duplicato.
Note / rischi: nessuno noto.
~~~

## Da evitare

~~~text
fix
modifiche
aggiornamento
finale
~~~

Questi messaggi non permettono di ricostruire il processo. Anche un commit
parziale può essere accettabile, per esempio alla fine di una lezione, ma deve
spiegare chiaramente dove si è arrivati e che cosa resta da fare; il codice
incompleto non va invece integrato in main senza dichiararlo.

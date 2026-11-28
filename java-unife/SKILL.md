---
name: java-unife
description: Usa questa skill quando devo scrivere, rivedere, spiegare o fare debug di codice Java per i corsi universitari (OOP, strutture dati, eccezioni, test).
---

# Java per l'università

## Convenzioni
- Versione target: Java 17 (se serve una versione diversa, dillo).
- Commenti in italiano, nomi di classi, metodi e variabili in inglese, con le convenzioni standard (PascalCase per le classi, camelCase per metodi e variabili).
- Una classe pubblica per file, con package esplicito.
- Preferisci l'incapsulamento: attributi `private`, accesso tramite metodi.
- Usa `equals`, `hashCode` e `toString` quando la classe viene confrontata o stampata.
- Gestisci le eccezioni in modo specifico, mai `catch (Exception e)` vuoto.
- Per i test usa JUnit 5, con almeno un caso normale e uno limite per ogni metodo.
- Non usare librerie esterne se la libreria standard basta.

## Quando spiego
- Prima il concetto (OOP, memoria, riferimenti), poi il codice.
- Per le strutture dati indica sempre la complessità di tempo e spazio.
- Segnala la differenza tra tipi primitivi e riferimenti, e tra `==` ed `equals`.
- Se una soluzione usa funzionalità recenti (record, stream, `var`, switch expression), indica da quale versione di Java sono disponibili.

## Quando rivedo o faccio debug
- Elenca prima i problemi che impediscono la compilazione, poi quelli di logica, poi lo stile.
- Spiega la causa dell'errore, non solo la correzione.
- Proponi una versione corretta del codice e indica cosa è cambiato.

## Sistemi Operativi in Java (concorrenza e sincronizzazione)

### Convenzioni
- Per creare thread preferisci `Runnable` (o `ExecutorService`) a estendere `Thread`.
- Per la mutua esclusione parti da `synchronized` e dai monitor (`wait`, `notify`, `notifyAll`); usa `ReentrantLock` e `Condition` quando serve più controllo.
- Per i semafori usa `java.util.concurrent.Semaphore`, indicando sempre il valore iniziale e perché.
- Chiama `wait()` sempre dentro un ciclo `while` che ricontrolla la condizione, mai con un semplice `if`.
- Gestisci `InterruptedException` in modo esplicito, senza ignorarla.
- Non usare `Thread.sleep` per "sincronizzare" i thread: serve solo a simulare tempi di lavoro.

### Problemi classici da saper impostare
- Produttore-consumatore (buffer limitato), lettori-scrittori, cena dei filosofi, barbiere addormentato.
- Per ogni soluzione indica quali condizioni di sicurezza e di vivacità garantisce (mutua esclusione, assenza di deadlock, assenza di starvation).

### Quando spiego
- Prima il concetto di sistema operativo (processo vs thread, race condition, sezione critica), poi il codice Java.
- Per ogni esempio individua la sezione critica e la risorsa condivisa.
- Mostra, quando utile, un'esecuzione problematica (interleaving) che causa l'errore.
- Per lo scheduling (FCFS, SJF, Round Robin, priorità) mostra il diagramma di Gantt e calcola tempo di attesa e di turnaround medi.

### Quando rivedo o faccio debug
- Cerca prima race condition, deadlock (ordine di acquisizione dei lock) e visibilità della memoria (`volatile`, `synchronized`).
- Segnala se il programma funziona solo per fortuna di temporizzazione.
- Proponi la correzione indicando quale proprietà ripristina.
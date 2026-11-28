---
name: sh-unife
description: Usa questa skill quando devo scrivere, rivedere, spiegare o fare debug di script shell (bash/sh) per i corsi universitari (comandi, pipe, redirezioni, script, gestione dei processi).
---

# Shell per l'università

## Convenzioni
- Shell target: bash su Linux/WSL; se lo script deve essere POSIX `sh`, dillo e non usare costrutti specifici di bash.
- Shebang esplicito (`#!/bin/bash` o `#!/bin/sh`) e, in bash, `set -euo pipefail` negli script non banali.
- Metti sempre tra virgolette le variabili (`"$var"`) e gestisci nomi di file con spazi.
- Usa `$(...)` al posto dei backtick; in bash usa `[[ ... ]]` per i test.
- Non analizzare l'output di `ls`; usa glob o `find`.
- Controlla il numero e la validità degli argomenti, con messaggio d'uso e codice di uscita diverso da 0 in caso di errore.
- Commenti in italiano, nomi di variabili e funzioni in inglese.
- Prima di comandi distruttivi (`rm`, `mv`, sovrascritture) mostra cosa verrebbe toccato.

## Quando spiego
- Prima cosa fa il comando o la pipeline (processi, flussi stdin/stdout/stderr), poi la sintassi.
- Spiega le redirezioni (`>`, `>>`, `2>&1`, `<`) e la differenza tra pipe e redirezione.
- Segnala le differenze tra bash e POSIX `sh` e i comportamenti diversi tra Linux e altri sistemi.
- Per i comandi più comuni (`grep`, `sed`, `awk`, `find`, `xargs`) mostra un esempio minimo.

## Quando rivedo o faccio debug
- Suggerisci `shellcheck` e `bash -x` per tracciare l'esecuzione.
- Cerca prima variabili non quotate, errori nei test e gestione degli errori mancante.
- Spiega la causa del problema e proponi lo script corretto.

## Sistemi Operativi in shell (processi, segnali, pipe, file system)

### Convenzioni
- Gli esempi sono in bash; se lo script deve essere POSIX `sh`, evita array, `[[ ]]`, `pipefail` e `PIPESTATUS`, e segnalalo.
- Cattura sempre l'exit status (`$?`) subito dopo il comando, prima di eseguirne un altro. Convenzioni: `0` successo, `126` non eseguibile, `127` comando non trovato, `128+N` terminato dal segnale N (es. `130` per SIGINT, `143` per SIGTERM).
- Per i processi in background salva `$!` subito dopo l'`&` e attendi con `wait "$pid"`, che restituisce l'exit status di quel figlio; `wait` senza argomenti attende tutti i figli ma restituisce sempre 0.
- Nei file temporanei usa `mktemp` / `mktemp -d`, e ripulisci con `trap ... EXIT`; non costruire nomi a mano.
- Un `trap` viene eseguito solo quando il comando in primo piano termina: per un'attesa interrompibile usa `comando & wait $!`, non un comando lungo in foreground.
- Dentro un `trap` per `INT`/`TERM` termina esplicitamente con `exit` (di solito `exit 130`/`143`), altrimenti lo script prosegue.
- `SIGKILL` e `SIGSTOP` non si possono catturare né ignorare con `trap`.
- Ricorda che le pipeline e `$(...)` eseguono in subshell: le variabili modificate lì dentro non tornano alla shell padre.
- Prima di `kill`, `rm -r`, `chmod -R` o `find ... -delete` mostra cosa verrebbe colpito.

### Quando usare ogni comando
- `&`: per lanciare un comando in background; la shell continua subito. `$!` contiene il PID dell'ultimo, `$$` quello della shell corrente.
- `wait [pid]`: per attendere uno o tutti i figli e ricavarne lo stato. Senza `wait`, lo script può terminare prima dei figli.
- `jobs`, `fg`, `bg`, `Ctrl+Z`: per gestire i job in una shell interattiva (negli script non servono).
- `nohup comando &`: per far sopravvivere un processo alla chiusura del terminale (`SIGHUP`).
- `kill [-SEGNALE] pid`: per inviare un segnale (default `SIGTERM`, che chiede una terminazione pulita). Usa `kill -9` (`SIGKILL`) solo se il processo non risponde. `kill -0 pid` verifica se il processo esiste e se puoi segnalarlo, senza inviare nulla. `kill -l` elenca i segnali.
- `pkill` / `pgrep nome`: per cercare o segnalare processi per nome; controlla sempre prima con `pgrep -a`.
- `trap 'azioni' SEGNALI`: per eseguire codice alla ricezione di un segnale o all'uscita (`EXIT`). `trap - SEGNALE` ripristina il comportamento predefinito, `trap '' SEGNALE` lo ignora.
- `ps -o pid,ppid,stat,cmd` (e `ps -ef`, `top`): per osservare i processi, i genitori (`PPID`) e lo stato (`Z` = zombie, `S` = sleeping, `R` = running).
- `|` (pipe): per collegare stdout di un comando a stdin del successivo; i processi della pipeline girano in parallelo.
- `>`, `>>`, `<`, `2>`, `2>&1`, `&>`: redirezioni di stdout, stderr e stdin (`&>` e `|&` sono specifici di bash). L'ordine conta: `cmd > file 2>&1` redirige entrambi su file, `cmd 2>&1 > file` no.
- `<<EOF`: here-document, per passare più righe come stdin.
- `mkfifo nome`: per creare una pipe con nome, che permette la comunicazione tra processi non imparentati. Aprire una FIFO blocca finché non sono aperti entrambi gli estremi.
- `exec comando`: per sostituire la shell con il comando (nessun ritorno); `exec 3>file` apre un descrittore aggiuntivo senza lanciare nulla.
- `( ... )`: per eseguire in una subshell (modifiche a variabili e `cd` restano locali); `{ ...; }` esegue nella shell corrente.
- `ulimit -a` / `umask`: per vedere i limiti delle risorse e la maschera dei permessi dei nuovi file.
- `ls -l`, `stat`, `chmod`, `chown`, `find ... -type f -exec ... {} +`, `find ... -print0 | xargs -0`: per ispezionare e gestire file, permessi e proprietari, anche con nomi contenenti spazi.

### Schema 1: pulizia con trap e gestione dei segnali
```bash
#!/bin/bash
set -euo pipefail

tmpdir=$(mktemp -d)

cleanup() {
    rm -rf -- "$tmpdir"
}
trap cleanup EXIT                               # eseguita a ogni uscita
trap 'echo "Interrotto" >&2; exit 130' INT TERM # poi l'EXIT trap ripulisce

echo "Lavoro in $tmpdir (PID $$)"
sleep 30 &                                      # attesa interrompibile
wait $!
```

### Schema 2: più processi in background e controllo degli stati
```bash
#!/bin/bash

if [ "$#" -lt 1 ]; then
    echo "Uso: $0 file..." >&2
    exit 2
fi

pids=()
for f in "$@"; do
    gzip -k -- "$f" &
    pids+=("$!")
done

fail=0
for pid in "${pids[@]}"; do
    if ! wait "$pid"; then
        echo "Il processo $pid è fallito" >&2
        fail=1
    fi
done

exit "$fail"
```

### Schema 3: produttore e consumatore con una FIFO
```bash
#!/bin/bash
set -u

dir=$(mktemp -d)
fifo="$dir/canale"
mkfifo "$fifo"
trap 'rm -rf -- "$dir"' EXIT

producer() {
    for i in 1 2 3 4 5; do
        echo "messaggio $i"
        sleep 1
    done
}

producer > "$fifo" &          # il produttore scrive (si blocca finché c'è un lettore)
pid=$!

while read -r line; do        # il consumatore legge finché il produttore chiude
    echo "Ricevuto: $line"
done < "$fifo"

wait "$pid"
```

### Quando spiego
- Prima il modello (processo, PID/PPID, descrittori 0/1/2, ereditarietà dell'ambiente), poi la sintassi.
- Per le pipeline mostra quali processi vengono creati e come sono collegati.
- Spiega la differenza tra segnale, exit status e output, e tra pipe anonima (`|`) e con nome (`mkfifo`).
- Mostra l'equivalente in C quando utile: `&` ~ `fork`, `wait` ~ `waitpid`, `|` ~ `pipe` + `dup2`, `trap` ~ `sigaction`, `exec` ~ `exec*`.

### Quando rivedo o faccio debug
- Cerca prima variabili non quotate, `$?` letto troppo tardi, figli non attesi con `wait`, `trap` mancanti per la pulizia dei file temporanei e variabili perse nelle subshell.
- Suggerisci `shellcheck`, `bash -x` per tracciare, `strace -f` per vedere le chiamate di sistema e `ps` per verificare i processi.
- Segnala l'uso di costrutti specifici di bash in script che devono essere POSIX.
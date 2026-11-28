---
name: c-unife
description: Usa questa skill quando devo scrivere, rivedere, spiegare o fare debug di codice C per i corsi universitari (puntatori, memoria dinamica, stringhe, strutture dati, Makefile).
---

# C per l'università

## Convenzioni
- Standard target: C11 (se il corso richiede C99 o altro, dillo).
- Compilazione: `gcc -std=c11 -Wall -Wextra -pedantic -g`; i warning vanno risolti, non ignorati.
- Commenti in italiano, nomi di funzioni e variabili in inglese, in snake_case.
- Ogni `malloc`/`calloc` ha il controllo del risultato e un `free` corrispondente; indica chi possiede la memoria.
- Per l'input usa `fgets` o `scanf` con limite di larghezza, mai `gets`; per formattare usa `snprintf`, non `sprintf`.
- Usa `size_t` per dimensioni e indici, `const` per i parametri non modificati.
- Header con include guard; dichiarazioni nei `.h`, definizioni nei `.c`.
- Per progetti con più file fornisci un `Makefile` minimale.

## Quando spiego
- Prima il modello di memoria (stack, heap, dati statici), poi il codice.
- Per i puntatori disegna lo schema indirizzo/valore in ASCII.
- Segnala sempre comportamenti indefiniti o dipendenti dall'implementazione (overflow, accessi fuori dai limiti, uso dopo `free`).
- Per le strutture dati indica la complessità di tempo e spazio.

## Quando rivedo o faccio debug
- Elenca prima gli errori di compilazione, poi quelli di memoria, poi quelli di logica, poi lo stile.
- Suggerisci strumenti adatti: `gdb`, `valgrind --leak-check=full`, `-fsanitize=address,undefined`.
- Spiega la causa dell'errore, non solo la correzione.

## Sistemi Operativi in C (processi, pipe, segnali)

### Convenzioni
- Controlla sempre il valore di ritorno di `fork`, `pipe`, `waitpid`, `read`, `write`, `sigaction`; in caso di errore usa `perror` e termina.
- Compila con `gcc -std=c11 -D_POSIX_C_SOURCE=200809L -Wall -Wextra -pedantic -g`.
- Dopo `fork` distingui sempre i tre casi: `-1` errore, `0` figlio, `>0` padre (valore = PID del figlio).
- Ogni processo chiude subito gli estremi della pipe che non usa.
- Ogni figlio creato va atteso con `wait`/`waitpid`, per non lasciare processi zombie.
- Nel figlio, se `exec*` fallisce, termina con `_exit`, non con `exit` (evita di svuotare due volte i buffer di stdio).
- Per i segnali preferisci `sigaction` a `signal`; nei gestori usa solo funzioni async-signal-safe (`write`, `_exit`), mai `printf` o `malloc`, e comunica con il programma tramite variabili `volatile sig_atomic_t`.

### Quando usare ogni funzione
- `fork()`: per creare un nuovo processo, copia del chiamante. Va chiamata prima di tutto quello che i due processi devono condividere (per esempio la pipe).
- `exec*()` (`execl`, `execvp`...): per far eseguire al figlio un altro programma. Non ritorna se ha successo.
- `wait()` / `waitpid(pid, &status, 0)`: il padre attende la fine del figlio e ne legge lo stato (`WIFEXITED`, `WEXITSTATUS`, `WIFSIGNALED`). Usa `waitpid` per attendere un figlio specifico.
- `pipe(fd)`: per far comunicare processi imparentati in una sola direzione. `fd[0]` è l'estremo di lettura, `fd[1]` quello di scrittura. Va chiamata **prima** della `fork`. Per comunicare nei due versi servono due pipe.
- `close(fd)`: per chiudere gli estremi inutilizzati. È indispensabile: `read` restituisce 0 (fine file) solo quando **tutti** gli estremi di scrittura sono chiusi, quindi un estremo dimenticato aperto blocca il lettore per sempre.
- `read` / `write`: per leggere e scrivere sui descrittori. Possono trasferire meno byte del richiesto; controlla il valore di ritorno e gestisci `EINTR`. Scrivere su una pipe senza lettori genera `SIGPIPE`.
- `dup2(old, new)`: per redirigere stdin/stdout verso una pipe o un file (tipico delle pipeline, prima di `exec`).
- `kill(pid, sig)`: per inviare un segnale a un processo (`getppid()` per il padre).
- `sigaction()`: per installare un gestore. `signal()` ha comportamenti che variano tra sistemi (il gestore può essere rimosso dopo la prima chiamata), quindi va usata solo per `SIG_IGN` e `SIG_DFL`.
- `pause()`, `sigsuspend()`: per attendere un segnale. `pause()` ha una race condition (il segnale può arrivare tra il controllo della variabile e la pausa), quindi per un'attesa corretta usa `sigprocmask` + `sigsuspend`.
- `alarm(n)`: per ricevere `SIGALRM` dopo `n` secondi (timeout semplici).
- Segnali tipici: `SIGINT` (Ctrl+C), `SIGTERM` (terminazione gentile), `SIGKILL` e `SIGSTOP` (non catturabili), `SIGUSR1/2` (uso libero), `SIGCHLD` (un figlio è terminato), `SIGPIPE`.

### Schema 1: padre e figlio comunicano con una pipe
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); exit(EXIT_FAILURE); }

    pid_t pid = fork();
    if (pid == -1) { perror("fork"); exit(EXIT_FAILURE); }

    if (pid == 0) {                         /* figlio: scrive */
        close(fd[0]);                       /* chiude la lettura */
        const char *msg = "ciao dal figlio";
        if (write(fd[1], msg, strlen(msg) + 1) == -1) perror("write");
        close(fd[1]);
        _exit(EXIT_SUCCESS);
    }

    close(fd[1]);                           /* padre: chiude la scrittura */
    char buf[64];
    ssize_t n = read(fd[0], buf, sizeof buf - 1);
    if (n == -1) { perror("read"); exit(EXIT_FAILURE); }
    buf[n] = '\0';
    printf("Padre ha ricevuto: %s\n", buf);
    close(fd[0]);

    int status;
    if (waitpid(pid, &status, 0) == -1) { perror("waitpid"); exit(EXIT_FAILURE); }
    if (WIFEXITED(status)) printf("Figlio terminato con %d\n", WEXITSTATUS(status));
    return 0;
}
```

### Schema 2: il figlio avvisa il padre con un segnale
```c
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/wait.h>

static volatile sig_atomic_t got_signal = 0;

static void handler(int sig) {
    (void)sig;
    got_signal = 1;                         /* solo operazioni sicure */
}

int main(void) {
    struct sigaction sa;
    memset(&sa, 0, sizeof sa);
    sa.sa_handler = handler;
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART;               /* riavvia le chiamate interrotte */
    if (sigaction(SIGUSR1, &sa, NULL) == -1) { perror("sigaction"); exit(EXIT_FAILURE); }

    pid_t pid = fork();                     /* il gestore è installato PRIMA della fork */
    if (pid == -1) { perror("fork"); exit(EXIT_FAILURE); }

    if (pid == 0) {
        kill(getppid(), SIGUSR1);
        _exit(EXIT_SUCCESS);
    }

    if (waitpid(pid, NULL, 0) == -1) { perror("waitpid"); exit(EXIT_FAILURE); }
    if (got_signal) printf("Il padre ha ricevuto SIGUSR1\n");
    return 0;
}
```

### Quando spiego
- Prima il modello (processi, tabella dei descrittori, cosa viene copiato da `fork`), poi il codice.
- Mostra, quando utile, lo schema dei descrittori di padre e figlio prima e dopo le `close`.
- Indica cosa succede se si dimentica una `close` (lettura bloccata) o una `wait` (zombie).

### Quando rivedo o faccio debug
- Cerca prima estremi di pipe non chiusi, figli non attesi, uso di funzioni non sicure nei gestori e controlli mancanti sui ritorni.
- Suggerisci `strace -f` per seguire le chiamate di sistema di padre e figli e `ps` per vedere gli zombie.

## File system e directory in C (opendir, readdir, stat...)

### Convenzioni
- Compila con `gcc -std=c11 -D_POSIX_C_SOURCE=200809L -Wall -Wextra -pedantic -g`.
- Controlla sempre il ritorno di `opendir`, `readdir`, `stat`/`lstat`, `closedir`; in caso di errore usa `perror` (meglio ancora `perror(percorso)`).
- Ogni `opendir` ha il suo `closedir`, anche nei percorsi di errore e nella ricorsione.
- `readdir` restituisce `NULL` sia a fine directory sia per errore: azzera `errno` prima di ogni chiamata e controllalo dopo il ciclo.
- Salta sempre le voci `.` e `..`, altrimenti la visita ricorsiva non termina.
- Costruisci i percorsi con `snprintf` e controlla il troncamento; non usare `strcat` su buffer di dimensione fissa senza controlli.
- Per sapere il tipo di un file usa `lstat` + `S_ISDIR`/`S_ISREG`/`S_ISLNK`, non il campo `d_type` (non portabile).
- Nelle visite ricorsive usa `lstat`, non `stat`, per non seguire i link simbolici ed evitare cicli infiniti.
- Non fare assunzioni sull'ordine delle voci restituite da `readdir`: non è ordinato.

### Quando usare ogni funzione
- `opendir(path)`: per aprire una directory e ottenere un `DIR *`. Restituisce `NULL` se non esiste, non è una directory o mancano i permessi.
- `readdir(dir)`: per leggere la voce successiva (`struct dirent *`). Il nome è in `d_name`. Il puntatore restituito è valido solo fino alla chiamata successiva su quel `DIR`, quindi copia il nome se ti serve dopo.
- `closedir(dir)`: per chiudere la directory e liberare il descrittore. Va chiamata sempre; dimenticarla esaurisce i descrittori nelle visite ricorsive.
- `rewinddir(dir)`: per ricominciare la lettura dall'inizio senza riaprire la directory.
- `stat(path, &st)`: per leggere i metadati (tipo, dimensione `st_size`, permessi `st_mode`, tempi) seguendo i link simbolici.
- `lstat(path, &st)`: come `stat`, ma se `path` è un link simbolico descrive il link stesso. Usala quando visiti directory.
- `fstat(fd, &st)`: come `stat`, ma su un descrittore già aperto.
- `mkdir(path, mode)`: per creare una directory (es. `0755`, ridotto dalla `umask`).
- `rmdir(path)`: per eliminare una directory **vuota**; per una piena devi prima svuotarla.
- `unlink(path)`: per eliminare un file (o un link simbolico).
- `rename(old, new)`: per rinominare o spostare dentro lo stesso file system.
- `chdir(path)` / `getcwd(buf, size)`: per cambiare e leggere la directory corrente del processo. `chdir` cambia la directory di tutto il processo, quindi attenzione nei programmi con più thread.
- `access(path, mode)`: per un controllo rapido dei permessi, ma tra il controllo e l'uso il file può cambiare; per operazioni sicure è meglio provare direttamente `open` e gestire l'errore.
- `realpath(path, NULL)`: per ottenere il percorso assoluto; il risultato va liberato con `free`.

### Schema 1: elencare una directory con tipo e dimensione
```c
#include <dirent.h>
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/stat.h>

int main(int argc, char *argv[]) {
    const char *path = (argc > 1) ? argv[1] : ".";

    DIR *dir = opendir(path);
    if (dir == NULL) { perror(path); exit(EXIT_FAILURE); }

    struct dirent *entry;
    while ((errno = 0, entry = readdir(dir)) != NULL) {
        if (strcmp(entry->d_name, ".") == 0 || strcmp(entry->d_name, "..") == 0)
            continue;

        char full[PATH_MAX];
        int len = snprintf(full, sizeof full, "%s/%s", path, entry->d_name);
        if (len < 0 || (size_t)len >= sizeof full) {
            fprintf(stderr, "percorso troppo lungo: %s\n", entry->d_name);
            continue;
        }

        struct stat st;
        if (lstat(full, &st) == -1) { perror(full); continue; }

        char type = S_ISDIR(st.st_mode) ? 'd'
                  : S_ISREG(st.st_mode) ? '-'
                  : S_ISLNK(st.st_mode) ? 'l' : '?';
        printf("%c %10lld  %s\n", type, (long long)st.st_size, entry->d_name);
    }
    if (errno != 0) perror("readdir");   /* NULL per errore, non per fine directory */

    if (closedir(dir) == -1) perror("closedir");
    return 0;
}
```

### Schema 2: visita ricorsiva
```c
#include <dirent.h>
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <string.h>
#include <sys/stat.h>

static void visit(const char *path, int depth) {
    DIR *dir = opendir(path);
    if (dir == NULL) { perror(path); return; }

    struct dirent *entry;
    while ((errno = 0, entry = readdir(dir)) != NULL) {
        if (strcmp(entry->d_name, ".") == 0 || strcmp(entry->d_name, "..") == 0)
            continue;

        char full[PATH_MAX];
        int len = snprintf(full, sizeof full, "%s/%s", path, entry->d_name);
        if (len < 0 || (size_t)len >= sizeof full) continue;

        struct stat st;
        if (lstat(full, &st) == -1) { perror(full); continue; }

        printf("%*s%s\n", depth * 2, "", entry->d_name);
        if (S_ISDIR(st.st_mode))          /* con lstat i link simbolici NON sono seguiti */
            visit(full, depth + 1);
    }
    if (errno != 0) perror("readdir");
    closedir(dir);                         /* sempre, a ogni livello */
}

int main(int argc, char *argv[]) {
    visit(argc > 1 ? argv[1] : ".", 0);
    return 0;
}
```

### Quando spiego
- Prima il modello (directory = file con elenco di nomi e inode; `DIR *` come "flusso" di voci), poi il codice.
- Distingui nome (`d_name`), percorso completo e metadati (`struct stat`).
- Spiega perché servono `.` e `..` e cosa succede se non si saltano.
- Indica che la ricorsione tiene aperti tanti `DIR` quanti sono i livelli, quindi profondità e limite di descrittori contano.

### Quando rivedo o faccio debug
- Cerca prima `closedir` mancanti (anche nei rami di errore), `errno` non azzerato prima di `readdir`, percorsi costruiti senza controllo di lunghezza e uso di `stat` al posto di `lstat` nelle ricorsioni.
- Segnala puntatori a `d_name` usati dopo un'altra `readdir`.
- Suggerisci `strace` per vedere le chiamate di sistema e `valgrind` per i descrittori e la memoria non liberati.
# Happy Little Students

Gioco di carte a turni per terminale, scritto in C: da 2 a 4 studenti universitari si contendono i **CFU** (crediti formativi) giocando carte, scatenando effetti e cercando di non accumulare troppe carte Ostacolo. Vince chi arriva per primo a **60 CFU**, oppure l'ultimo studente rimasto in gioco.

Progetto finale del corso di Programmazione 1 del CdL in Informatica (Università di Cagliari).

## Caratteristiche

- Da **2 a 4 giocatori** in locale, sullo stesso terminale (hot-seat)
- **4 personaggi** con bonus/malus diversi in base al tipo di ostacolo del turno
- Mazzo di **carte CFU** con effetti: punto, istantanee, salvataggio
- Mazzo di **carte Ostacolo** (Studio, Sopravvivenza, Sociale, Esame) che portano all'eliminazione
- **Salvataggio e caricamento** della partita (file binari `.sav`)
- **Log** della partita in `log.txt`
- Interfaccia colorata con codici ANSI, schermata che si pulisce tra un turno e l'altro

## Requisiti

- Un compilatore C compatibile con lo standard C99 (GCC, Clang, MinGW)
- (Opzionale) CMake 3.27 o superiore
- Un terminale con supporto ai colori ANSI

Il codice gestisce la pulizia dello schermo su Windows, macOS e Linux.

## Compilazione

### Con CMake

```bash
cmake -S . -B build
cmake --build build
```

L'eseguibile si chiama `Progetto_Finale`.

### Direttamente con GCC

```bash
gcc -std=c99  -o happy_little_students main.c librerie/*.c
```

## Avvio

**Esegui il gioco dalla cartella principale del progetto**, perché i percorsi dei file sono relativi (`file_utili/` e `salvataggi/`):

```bash
./happy_little_students      # oppure il percorso dell'eseguibile generato da CMake
```

All'avvio:

1. Premi un tasto per superare la schermata del titolo.
2. Scegli se **caricare un salvataggio** esistente o crearne uno nuovo (inserisci il nome senza l'estensione `.sav`).
3. Per una nuova partita, indica il numero di giocatori (2–4) e i loro nomi. A ciascuno viene assegnato un personaggio casuale e vengono distribuite 5 carte CFU.

## Come si gioca

### Struttura di un turno

1. Ogni giocatore pesca fino ad avere **5 carte CFU** in mano e viene scoperta una **carta Ostacolo**.
2. A turno, ogni giocatore può:
   - `1` giocare una carta CFU punto dalla propria mano
   - `2` controllare lo stato degli altri giocatori
   - `0` uscire dalla partita
3. Si applicano i **bonus/malus dei personaggi** in base al tipo della carta Ostacolo scoperta.
4. Si attivano gli **effetti delle carte punto**, in ordine decrescente di punteggio.
5. Tutti possono giocare **carte istantanee**.
6. Si calcola il punteggio finale del turno:
   - il valore più **alto** vince e guadagna tanti CFU quanto il valore della carta; in caso di pareggio vincono tutti i giocatori a pari merito
   - il valore più **basso** perde: se i perdenti sono più di uno si gioca un **turno di spareggio**
   - il perdente può giocare una carta **Salva** o **Dirotta** per evitare la carta Ostacolo; altrimenti la prende
   - se tutti sono a pari punteggio non c'è né vincitore né perdente
7. A fine turno ogni giocatore guadagna **1 CFU per ogni carta Ostacolo** che possiede.

### Vittoria

- Il primo giocatore a raggiungere **60 CFU** vince (se più giocatori superano la soglia nello stesso turno, vincono tutti).
- Se rimane **un solo giocatore** in gioco, vince lui.

### Eliminazione

Un giocatore viene eliminato (le sue carte Ostacolo tornano nel mazzo, le sue carte CFU negli scarti) se possiede:

- almeno una carta Ostacolo di ciascuno dei tre tipi **Studio, Sopravvivenza e Sociale**, oppure
- **tre carte** dello stesso tipo.

Le carte **Esame** fungono da jolly: contano come carta di qualunque tipo e peggiorano la situazione (ad esempio, con 1 carta Esame bastano due carte dello stesso tipo o due tipi diversi per essere eliminati; con 3 carte Esame si è eliminati subito).

### Personaggi

I bonus si sommano al punteggio della carta giocata quando la carta Ostacolo del turno è del tipo indicato.

| Personaggio   | Studio | Sopravvivenza | Sociale | Esame |
|---------------|:------:|:-------------:|:-------:|:-----:|
| Andreosauro   |   +1   |       0       |   −1    |   0   |
| Federicosauro |    0   |      −1       |   +1    |   0   |
| Lucasauro     |   −1   |      +1       |    0    |   0   |
| Ricosauro     |    0   |       0       |    0    |  +1   |

### Carte CFU

**Carte punto** (valore da 0 a 9), alcune con effetto:

| Effetto      | Descrizione |
|--------------|-------------|
| `SCARTAP`    | Scarta una carta punto senza effetto e aggiungi il suo valore al tuo punteggio |
| `RUBA`       | Guarda la mano di un collega e rubagli una carta |
| `SCAMBIADS`  | Scambia questa carta con quella di un altro giocatore (purché senza effetto) |
| `SCARTAE`    | Scarta una carta punto con effetto e aggiungi il suo valore al tuo punteggio |
| `SCARTAC`    | Scarta da una a tre carte dalla tua mano |
| `SCAMBIAP`   | Scambia il punteggio massimo e minimo del turno (dopo il calcolo di base) |
| `DOPPIOE`    | Raddoppia gli effetti delle carte che aumentano o diminuiscono il punteggio |
| `SBIRCIA`    | Guarda le prime due carte del mazzo, tienine una e scarta l'altra |
| `SCAMBIAC`   | Scambia le carte punto giocate da due giocatori |
| `ANNULLA`    | Annulla gli effetti di tutte le carte punto del turno |

**Carte istantanee** (si giocano dopo l'attivazione degli effetti punto):

| Carta                 | Effetto |
|-----------------------|---------|
| Usa ChatGPT           | `AUMENTA`: +2 CFU al punteggio del turno di un giocatore a scelta |
| Copia dal collega     | `DIMINUISCI`: −2 CFU al punteggio del turno di un giocatore a scelta |
| Scambio di esame      | `INVERTI`: inverte punteggio minimo e massimo del turno |

**Carte per evitare l'ostacolo** (le gioca solo il perdente del turno):

| Carta               | Effetto |
|---------------------|---------|
| Esame di recupero   | `SALVA`: la carta Ostacolo va in fondo al mazzo |
| Snitcha il collega  | `DIROTTA`: la carta Ostacolo passa a un altro giocatore a scelta |

> Se non hai carte punto giocabili, scarti la mano e ne peschi altre 5.

## Salvataggi e log

- La partita viene **salvata automaticamente all'inizio di ogni turno** nel file scelto, dentro la cartella `salvataggi/` (estensione `.sav`, formato binario).
- Per riprendere una partita, all'avvio scegli di caricare un salvataggio e digita il nome del file senza estensione.
- Gli eventi della partita (vincitori e perdenti dei turni, eliminazioni, salvataggi caricati…) vengono scritti in `log.txt`, che viene azzerato a ogni avvio.

## Struttura del progetto

```
.
├── main.c                    # Ciclo di gioco principale
├── CMakeLists.txt
├── file_utili/               # Dati del gioco, modificabili senza ricompilare
│   ├── carte.txt             #   carte CFU
│   ├── ostacoli.txt          #   carte Ostacolo
│   └── personaggi.txt        #   personaggi e relativi bonus/malus
├── salvataggi/               # File di salvataggio (.sav)
└── librerie/
    ├── struttureGioco.h      # Strutture dati (liste concatenate) ed enum
    ├── macro.h               # Costanti (giocatori, soglia di vittoria, percorsi…)
    ├── gioco.c / .h          # Turni, effetti delle carte, eliminazioni, fine partita
    ├── giocatori.c / .h      # Creazione e stampa dei giocatori
    ├── personaggi.c / .h     # Caricamento e stampa dei personaggi
    ├── carteCfu.c / .h       # Mazzo CFU: caricamento, mescolamento, pesca
    ├── carteOstacolo.c / .h  # Mazzo Ostacolo
    ├── calcoloPunteggi.c / .h# Calcolo di massimi, minimi, vincitori e perdenti
    ├── salvataggi.c / .h     # Salvataggio e caricamento su file binario
    ├── funzioniUtili.c / .h  # Numeri casuali e pulizia dello schermo
    └── ANSI-color-codes.h    # Codici colore ANSI
```

Mazzi, mani e giocatori sono implementati con **liste concatenate** allocate dinamicamente.

## Personalizzare il gioco

Le carte e i personaggi si leggono da file di testo all'avvio, quindi puoi modificarli senza toccare il codice.

**`file_utili/carte.txt`** — una carta per riga:

```
<copie> <codice effetto> <valore CFU> <nome>
```

Il codice effetto corrisponde alla posizione nell'enum `Effetto` in `struttureGioco.h` (`0` = nessuno, `1` = `SCARTAP`, `2` = `RUBA`, … `15` = `DIROTTA`).

**`file_utili/personaggi.txt`** — un personaggio per riga:

```
<bonus Studio> <bonus Sopravvivenza> <bonus Sociale> <bonus Esame> <nome>
```

**`file_utili/ostacoli.txt`** — quattro blocchi (Studio, Sopravvivenza, Sociale, Esame). Ogni blocco inizia con il numero di carte, seguito da due righe per carta: nome e descrizione.

Soglia di vittoria, numero di giocatori e carte in mano si cambiano in `librerie/macro.h` (`PUNTEGGIO_VITTORIA`, `NUM_MIN_GIOCATORI`, `NUM_MAX_GIOCATORI`, `MAX_CARTE_MANO`).

## Autore

Michele Chillotti — Università di Cagliari

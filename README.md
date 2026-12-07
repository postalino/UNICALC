# UNICALC — Calcolatrice digitale a porte logiche

![Simulatore: Logicly](https://img.shields.io/badge/simulatore-Logicly-1f6feb)
![Architettura: 5 bit](https://img.shields.io/badge/ALU-5%20bit-success)
![Corso: Architettura degli Elaboratori](https://img.shields.io/badge/corso-Architettura%20degli%20Elaboratori-orange)
![Licenza: MIT](https://img.shields.io/badge/licenza-MIT-blue)

Calcolatrice digitale progettata **da zero con sole porte logiche** (AND, OR, NOT, XOR) e flip-flop, simulata in [Logicly](https://logic.ly/).
Esegue **somma, sottrazione e moltiplicazione** su operandi a 5 bit, con tastiera a contatore, memoria del risultato, rilevazione dell'overflow e visualizzazione in decimale su display a 7 segmenti.

> *A digital calculator built from scratch out of logic gates and flip-flops: a 5-bit ALU (add, subtract, multiply), a ripple-counter keypad, D flip-flop result memory, overflow detection and a binary-to-decimal driver for two 7-segment displays.*

▶️ **[Guarda la demo su YouTube](https://youtu.be/zGFz0-3X-FE)** · 📄 **[Relazione completa (PDF)](docs/UNICALC_Relazione.pdf)**

![Circuito completo di UNICALC](img/circuito-completo.png)

---

## Indice

- [Funzionalità](#funzionalità)
- [Architettura](#architettura)
- [Come usarla](#come-usarla)
- [Struttura del repository](#struttura-del-repository)
- [Limiti noti e sviluppi futuri](#limiti-noti-e-sviluppi-futuri)
- [Autore](#autore)
- [Licenza](#licenza)

## Funzionalità

| Funzione | Dettagli |
|---|---|
| ➕ Somma | 5 bit + 5 bit (0–31), carry finale usato come overflow |
| ➖ Sottrazione | 5 bit − 5 bit su numeri naturali, il prestito finale segnala un risultato negativo |
| ✖️ Moltiplicazione | 5 bit × 5 bit con risultato a 7 bit |
| 🔢 Input | Due tastiere a contatore (0–31) con display della cifra inserita e tasto di reset |
| 💾 Memoria | 8 flip-flop D mantengono il risultato finché non si preme **RES** |
| ⚠️ Overflow | Display dedicato che mostra `1` quando il risultato non è valido |
| 🖥️ Output | Conversione binario → decimale su due display a 7 segmenti (00–99) |

## Architettura

![Schema a blocchi](img/schema-blocchi.png)

Il circuito è diviso in quattro blocchi principali, ognuno realizzato come chip integrato riutilizzabile in Logicly.

### 1. Chip di calcolo (`CALC_5BIT`)

**Sommatore a propagazione di riporto.** Un half-adder per il bit meno significativo e quattro full-adder in cascata. Il carry dell'ultimo full-adder è il bit di overflow.

<img src="img/sommatore.png" alt="Sommatore a 5 bit" width="480">

**Sottrattore.** Stessa struttura del sommatore, con half-subtractor e full-subtractor progettati a partire dalle rispettive tabelle di verità. Il prestito finale segnala un risultato negativo.

<img src="img/sottrattore.png" alt="Sottrattore a 5 bit" width="480">

**Moltiplicatore ad array.** 25 porte AND calcolano i prodotti parziali bit a bit, che vengono poi sommati riga per riga tramite catene di half-adder e full-adder.

<img src="img/moltiplicatore.png" alt="Moltiplicatore 5x5 bit" width="480">

**Selezione dell'operazione e memoria.** Porte AND abilitano gli ingressi del solo circuito scelto (PIÙ, MENO, PRODOTTO), così gli altri non alterano il risultato. Le uscite, unite da porte OR, pilotano 8 flip-flop D (5 bit di risultato, 2 bit extra per il prodotto, 1 di overflow) che conservano il valore fino al reset.

<img src="img/alu-selezione-memoria.png" alt="Selezione operazione e memoria" width="560">

### 2. Tastiera (ripple counter)

Contatore asincrono a 5 flip-flop T. Ogni pressione del tasto **IN** incrementa il valore da `00000` a `11111` (0–31), poi il contatore riparte da zero. Il tasto **RES** azzera l'input. Un convertitore BCD integrato mostra la cifra corrente.

<img src="img/tastiera.png" alt="Tastiera a ripple counter" width="560">

### 3. Convertitore binario → decimale (`BCD_TOT`)

Un display a 7 segmenti con 4 ingressi mostra valori esadecimali (0–F). Per visualizzare numeri decimali da 00 a 99 su due display è stata ricavata una **tabella di verità a 100 righe** (7 bit di ingresso → 8 linee di controllo). Ogni linea è implementata come somma di prodotti: un mintermine (porta AND con ingressi eventualmente negati) per ogni `1` della colonna, tutti uniti da una porta OR.

<img src="img/convertitore-bcd.png" alt="Convertitore BCD" width="380"> <img src="img/esempio-bcd-45.png" alt="Esempio: 0101101 visualizzato come 45" width="480">

*A destra: l'ingresso `0101101` viene visualizzato come **45**.*

## Come usarla

1. Installa [Logicly](https://logic.ly/) (Windows o macOS).
2. Apri [`circuito/unicalc.logicly`](circuito/unicalc.logicly).
3. Inserisci il primo operando premendo più volte **IN** sulla tastiera in alto. Il valore compare su *CIFRA INPUT*.
4. Inserisci il secondo operando con la tastiera in basso.
5. Scegli l'operazione: **PIÙ**, **MENO** o **PRODOTTO**.
6. Leggi il risultato su *RISULTATO* e controlla il display *OVERFLOW*.
7. Premi **RES** per azzerare il risultato prima di un nuovo calcolo.

## Struttura del repository

```
UNICALC/
├── circuito/
│   └── unicalc.logicly        # Progetto Logicly completo
├── docs/
│   └── UNICALC_Relazione.pdf  # Relazione tecnica (tabelle di verità, schemi, scelte progettuali)
├── img/                       # Immagini usate in questo README
├── LICENSE
└── README.md
```

## Limiti noti e sviluppi futuri

- **Range limitato.** Gli operandi e i risultati di somma e sottrazione sono a 5 bit (0–31). Non sono gestiti i numeri negativi.
- **Prodotti tra 100 e 127.** Il prodotto è salvato su 7 bit, ma i display arrivano a 99. In questo intervallo l'overflow non si attiva e il valore mostrato è errato.
- **Divisione assente.** Uno shift a destra coprirebbe solo la divisione per potenze di 2, perdendo il resto.

Possibili evoluzioni:

- Registri più ampi con rappresentazione in complemento a 2 per i numeri negativi.
- Un terzo display (000–999), che risolverebbe anche il problema dei prodotti tra 100 e 127.
- Un divisore sequenziale basato su sottrazioni ripetute (quoziente e resto).

## Autore

**Davide Senette**: progetto per il corso di *Architettura degli Elaboratori* (A.A. 2021/2022), Corso di Laurea in Informatica Applicata e Data Analytics, Università degli Studi di Cagliari.

## Licenza

Distribuito con licenza [MIT](LICENSE).

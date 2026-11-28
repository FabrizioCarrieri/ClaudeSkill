---
name: vhdl-unife
description: Usa questa skill quando devo scrivere, rivedere o spiegare codice VHDL per i corsi universitari (testbench, simulazione, sintesi).
---

# VHDL per l'università

## Convenzioni
- Usa `ieee.std_logic_1164` e `ieee.numeric_std`, mai `std_logic_arith`.
- Ogni entity ha un testbench con stimoli e `assert` espliciti.
- Commenti in italiano, nomi dei segnali in inglese.
- Versione target: VHDL-2008 (se il codice richiede una versione diversa, dillo).
- Dove rende il codice più compatto, usa cicli `for` e `for ... generate`, ma solo se restano sintetizzabili.
- Se non sei sicuro del comportamento di un componente hardware (flip-flop, latch, primitive di una specifica FPGA), verifica con una ricerca web, se disponibile, prima di rispondere.

## Quando spiego
- Prima il comportamento hardware, poi il codice.
- Segnala sempre le differenze tra simulazione e sintesi.
- Se una funzionalità è di VHDL-2008 o 2019 e non di 93/2002, indicalo.
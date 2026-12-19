# Manager della normativa: gli scarichi da Normattiva non riescono

Segnalazione del 19/12/2026.

## Il problema

Gli atti nuovi non entrano quasi più. L'errore è uguale per tutti:

> OpenData conosce l'atto, ma lo scarico non è riuscito.

Nelle pagine dei lavori il log del worker è vuoto, quindi da lì non si vede che cosa risponde OpenData. I controlli delle fonti già presenti invece riescono.

## Tentativi a mano del 19/12

| Lavoro | Ora | Atti | Entrati | Durata |
|---|---|---|---|---|
| #385 | 09:19 | d.l. 14/2017, l. 222/1985, d.lgs. 196/2021, d.l. 135/2018 | 0 su 4 | 50 minuti |
| #387 | 11:14 | d.l. 14/2017 | 0 su 1 | 12 minuti |

Sono circa 12 minuti ad atto: sembra una serie di tentativi che scadono.

## Giri notturni «Atti chiesti a Normattiva»

Ogni giro prova 10 atti. L'ultima colonna è la rilettura a rotazione delle 00:30 della stessa notte.

| Notte | Lavoro | Entrati | Durata | Fonti rilette |
|---|---|---|---|---|
| 14/12 | #346 | 8 | 40 minuti | 200 |
| 15/12 | #356 | 0 | 3h09 | rilettura interrotta dal blocco di Normattiva |
| 16/12 | #361 | 0 | 3h09 | nessuna trovata nell'elenco dei lavori |
| 17/12 | #369 | 10 | 8 minuti | 1 |
| 18/12 | #377 | 2 | 2h17 | 60 |
| 19/12 | #382 | 0 | 3h12 | 60 |

## Ipotesi da verificare

La rilettura di 60 fonti potrebbe consumare il margine di richieste ammesso da Normattiva, e gli scarichi che vengono dopo restano fermi. L'unica notte andata bene dopo il blocco è quella con 1 sola fonte riletta. È una coincidenza su poche notti, non una prova.

Da un'altra rete le pagine dei 4 atti su normattiva.it si aprono in meno di mezzo secondo. Da lì non è stato provato lo scarico OpenData.

## Che cosa serve

1. Vedere nel log che risposta dà OpenData allo scarico (429, 403, timeout o altro).
2. Provare una notte con la rilettura ridotta, o spostata dopo gli scarichi.
3. Segnare come non riuscito, o riuscito in parte, un giro che carica 0 atti su 10: oggi #382 risulta «Riuscito».
4. Scrivere il motivo vero nell'avviso del lavoro.

## Come verificare la correzione

Da «Atti mancanti» portare fino al testo il d.l. 14/2017 (gratis): deve comparire in «Da approvare». Poi controllare che il giro notturno successivo carichi gli atti previsti.

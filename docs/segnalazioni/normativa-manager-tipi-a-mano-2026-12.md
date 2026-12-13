# Manager della normativa: tipi di atto mancanti nell'inserimento a mano

Segnalazione del 13/12/2026, per @funforfun. Il codice da correggere è nel repository del manager, non in questo.

## Il problema

Il modulo «Aggiungi un atto a mano» (`/fonti/a-mano/`) non prevede il tipo «Decreto del Presidente della Repubblica». I tipi ammessi sono: costituzione, decreto, provvedimento, circolare, deliberazione, regolamento, ordinanza, linee guida.

Il caso concreto è il **d.P.R. 30 giugno 2000, n. 230** (regolamento sull'ordinamento penitenziario). Lo scarico automatico è fallito tre volte («OpenData conosce l'atto, ma lo scarico non è riuscito»), quindi resta solo l'inserimento a mano.

| Scelta nel modulo | Identificativo che ne nasce |
|---|---|
| tipo «Decreto», emanante «Presidente della Repubblica» | `urn:nir:presidente.repubblica:decreto:2000-06-30;230` |
| **quello usato da «Atti mancanti» e dagli altri d.P.R.** | `urn:nir:stato:decreto.del.presidente.della.repubblica:2000-06-30;230` |

L'identificativo non si può cambiare dopo il salvataggio. Con quello sbagliato ci aspettiamo che l'atto resti scollegato dai 16 articoli che lo citano e continui a comparire fra i mancanti. Per questo non è stato salvato.

## Come si riproduce

1. Fonti → «Aggiungi un atto» → «A mano».
2. Emanante «Presidente della Repubblica», tipo «Decreto», data 30/06/2000, numero 230, un testo con almeno un «Art. 1».
3. «Prova senza salvare»: l'identificativo mostrato è il primo della tabella.

Inviando il modulo con il tipo `decreto.del.presidente.della.repubblica`, la risposta è «Tipo di atto non previsto».

## Che cosa serve

1. Aggiungere al modulo il tipo `decreto.del.presidente.della.repubblica`. Con emanante vuoto l'identificativo deve essere `urn:nir:stato:decreto.del.presidente.della.repubblica:AAAA-MM-GG;N`.
2. Aggiungere anche `decreto.legge.luogotenenziale`, per il n. 1446/1918 (strade vicinali): lo scarico risponde «OpenData non tratta il tipo decreto.legge.luogotenenziale».
3. Facoltativo: se l'identificativo che sta per nascere non coincide con una voce di «Atti mancanti» con lo stesso anno e numero, avvisare già nella prova.

## Come si verifica

- La prova con d.P.R., 30/06/2000, n. 230 mostra `urn:nir:stato:decreto.del.presidente.della.repubblica:2000-06-30;230`.
- Dopo l'inserimento, il 230/2000 esce da «Atti mancanti» e i rinvii degli altri atti si collegano.

Il testo vigente al 13/12/2026 è già pronto: 136 articoli e 11 note di aggiornamento, tutti riconosciuti dalla prova senza salvare. Appena c'è il tipo, si può caricare.

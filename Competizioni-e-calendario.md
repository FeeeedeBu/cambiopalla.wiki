Ogni partita appartiene a una competizione: prima crei il campionato (e le coppe, i tornei, le amichevoli), poi le partite.

<img src="https://raw.githubusercontent.com/FeeeedeBu/cambiopalla/main/docs/img/competizione.png" width="260" alt="Competizione">

Nella scheda della **Competizione** scegli:

- **Tipo**: campionato, coppa, torneo o amichevoli.
- **Partite ufficiali**: se lo spegni (per esempio per le amichevoli), nelle statistiche puoi escluderle con il filtro "Solo ufficiali".
- **Formato delle partite**: al meglio dei 5, al meglio dei 3 o set fissi, con i punti del set e del tie-break. Si può cambiare sulla singola partita.
- **Convocati**: il massimo del regolamento e quanti liberi. L'app li controlla quando prepari la lista.
- **Fasi o gironi**: per esempio Andata e Ritorno, Girone A, Play-off.

<img src="https://raw.githubusercontent.com/FeeeedeBu/cambiopalla/main/docs/img/calendario.png" width="260" alt="Calendario"> <img src="https://raw.githubusercontent.com/FeeeedeBu/cambiopalla/main/docs/img/partita.png" width="260" alt="Scheda partita">

Nel **Calendario** le partite sono divise in "Da giocare" e "Giocate", con il risultato. Con **Partita** ne aggiungi una: competizione e fase, avversario, data e ora, casa o trasferta, palestra, giornata. Lo **stato** (da giocare, rinviata, giocata) si aggiorna da solo quando fai lo scouting: in corso dal primo set, giocata a fine partita.

## Importare il calendario da un file

Se hai il calendario in un file CSV o Excel (`.xlsx`), per esempio quello del girone pubblicato dalla federazione, tocca **Importa** in alto nel calendario e scegli il file.

<img src="https://raw.githubusercontent.com/FeeeedeBu/cambiopalla/main/docs/img/importa.png" width="260" alt="Anteprima dell'import">

Il file deve avere una riga d'intestazione e una riga per partita, con almeno la data e le squadre: "Squadra casa" e "Ospite", oppure "Avversario". Ora, palestra e giornata, se ci sono, vengono riconosciute da sole. Le ore possono essere scritte 18:30, 18.30 o come orario di Excel.

Prima di importare vedi l'anteprima:

- **La nostra squadra**: se il file è di tutto il girone, l'app indovina qual è la tua (il nome che compare in più partite). Se sbaglia, toccalo e scegli quello giusto: le partite delle altre squadre restano fuori.
- **Dove metterle**: la competizione e la fase in cui finiscono le partite.
- Le partite **già in calendario** (stessa data e stesso avversario) non sono selezionate, per non averle doppie.
- Quelle con un **problema** (data che non esiste, squadra mancante) non si possono importare; l'avviso dice quale riga del file guardare.
- Quelle con un **avviso** (per esempio l'ora mancante) si importano, ma poi vanno sistemate a mano: una partita senza ora entra alle 00:00.

Tocca **Importa N partite** e le ritrovi nel calendario.

---

← [3. Stagione e rosa](https://github.com/FeeeedeBu/cambiopalla/wiki/Stagione-e-rosa) · [5. Prima della partita: i convocati](https://github.com/FeeeedeBu/cambiopalla/wiki/Prima-della-partita-i-convocati) →

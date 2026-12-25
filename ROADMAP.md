# Roadmap

## Sito base
- [x] Scheletro statico: index.html, css, js, data/claims.json
- [x] Filtri per tema / schieramento / evidenza, schede espandibili con fonti e grafico
- [x] Widget Feedback (site-notes)
- [x] Prime 5 affermazioni con fonti verificate
- [ ] Deploy di site-notes con `myths-vs-data` in SITES (Alessio)
- [ ] Pubblicare su GitHub Pages (repo privato: serve decidere se renderlo pubblico)

## Contenuti
- [x] Seconda tornata: 10 affermazioni (15 totali)
- [x] Terza tornata: 15 affermazioni (30 totali), 7 sinistra/critico, 7 destra/mercato, 1 popolare
- [x] Leggere le 15 nuove schede prima del merge (Alessio)
- [x] Quarta tornata: 10 affermazioni (40 totali): 17 destra/mercato, 16 sinistra/critico, 7 popolari
- [x] Quinta tornata: 6 tesi di mercato (46 totali)
- [ ] Tesi di destra/mercato che reggono: nella quinta tornata regge bene solo quella sui sussidi di disoccupazione, le altre in parte o no
- [ ] Leggere le 6 schede della PR impilata, dopo la #6 (Alessio)
- [ ] Leggere le schede nuove e quelle modificate prima del merge della PR #6 (Alessio)
- [x] Fatti empirici aggiunti a `proprieta-furto`
- [x] Schede vecchie con fonti deboli o dati superati: aggiornate (SPIVA 2025, aiuti 2025, WIR 2026, affitto e dividendi con fonti lette)
- [x] Per ogni affermazione normativa: elenco dei fatti empirici sottostanti
- [ ] Aggiungere un dato primario (grafico proprio) dove OWID non basta (SPIVA, TIC, WID)
- [ ] Fisica e matematica (fase successiva)

## Idee
- [ ] Collegare le schede alle pagine di markets-first-principles
- [ ] Possibile figlio/sezione di "Capire il mondo" (non deciso)
- [ ] Sondaggi Clark Center (ex IGM Forum) come indicatore del consenso degli esperti

## Decisioni e cose provate
- **Tipi di affermazione**: `empirico` (riceve un verdetto), `normativo` (nessun verdetto: "questione di valori", si elencano i fatti empirici sottostanti), `definizione` (equivoco sul significato dei termini).
- **Scala di evidenza** (ispirata a GRADE): `consenso` (meta-analisi / consenso degli esperti), `misto`, `debole`, `nessun dato`, `non empirico`.
- **Bilanciamento**: affermazioni scelte da entrambi gli schieramenti; il campo `sides` (lista, anche piu' etichette) dice da chi viene l'affermazione: sinistra, destra, liberista, pro-mercato, critico del mercato, popolare. Le etichette sono una semplificazione; una tesi puo' venire da piu' parti (es. protezionismo).
- **Grafici**: iframe del grapher di Our World in Data (CC-BY) quando c'è; consenso degli esperti dai sondaggi Clark Center; dati primari (SPIVA, US Treasury TIC, WID).
- **Dump AI scartati come fonti**: i file in `sources/raw-ai-dumps/` hanno citazioni senza URL e alcune "realtà" di parte; usati solo come lista di affermazioni.
- **Widget Feedback**: copia identica di `site-notes/widget/notes-widget.js` (non modificarla qui).
- Fonti della terza tornata lette come abstract o comunicato: NBER, AEA ed econpapers, Anarkulova (Cambridge), Vogel e Hickel (LSE), ILO (comunicato, non il rapporto), Trinity 1998 (tramite Pfau 2015). Testo completo aperto, letti solo i passaggi citati: Marie e Pinotti (copia su archive.org), Haberl, Young (copia su un sito di Berkeley).
- Limite: spglobal e CBO bloccano il fetch automatico (403); le cifre SPIVA 2025 sono state lette in una copia del PDF, il link nella scheda è quello ufficiale.

## Log
- 2026-12-25: aggiunte 6 schede di mercato (46 totali) sul branch `claude/claims-batch-5`, PR impilata sulla #6
- 2026-12-25: aggiornate 8 schede online e aggiunte 10 (40 totali) sul branch `claude/claims-batch-4`, PR #6 in attesa di lettura
- 2026-12-24: terza tornata, 15 affermazioni (30 totali) lette da Alessio e unite a `main` (PR #5); `claims.json` ora caricato con `?v=`
- 2026-12-24: pulsante chiaro/scuro (`theme.js` di site-notes, all'inizio segue il sistema); widget note 2.1: sulla pagina resta solo il pulsante Feedback, i link al sito personale stanno nel pannello
- 2026-11-06: etichette di schieramento multiple (campo `sides`, aggiunte sinistra/destra/liberista); aggiunte 10 affermazioni (affitto, dividendi, rent control, dazi, disuguaglianza, immigrazione, divario di genere, debito 90%, carbon pricing, proprieta' come furto): 15 totali. Fonti non lette per intero: Nature (redirect), JSTOR/Nobel (403), Beracha-Johnson e Miller-Modigliani solo pagina bibliografica; nessun grafico OWID adatto trovato.
- 2026-11-06: repo pubblico, sito online su GitHub Pages: https://alessiomartini.github.io/myths-vs-data/
- 2026-11-06: progetto avviato: struttura, sito statico, 5 affermazioni verificate, feedback collegato a site-notes

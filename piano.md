# Piano – censimento registrazioni tefillot di Roma (1955-01-01 → 1978-12-31)

Regole: vedi `CLAUDE.md` (Torah.it escluso; "n.d." per i campi mancanti; conta solo la data di registrazione; ogni dato con URL).
Termini: vedi `termini.md`. Skill: `.claude/skills/archivi-sonori-ebraici/SKILL.md`.

## Budget ricerche web (~60 totali)
| Gruppo | Budget | Agente |
|---|---|---|
| A – Italia istituzionale | 16 | subagente A → `raw_A.md` |
| B – Israele e internazionale | 16 | subagente B → `raw_B.md` |
| C – discografia e web aperto | 18 | subagente C → `raw_C.md` |
| Riserva (coordinamento / verifica) | ~10 | io + verificatore (il verificatore apre link, non fa ricerche) |

Regola di arresto per ogni agente: stop dopo 10 ricerche consecutive senza novità.
L'apertura diretta di un URL (fetch) non conta come ricerca.

## Matrice fonte × termini
Legenda: ●● = combinazione prioritaria; ● = da provare; – = non pertinente / non tentare.
Colonne: RH = Rosh haShanà / Capodanno ebraico; K = Kippur / Kol Nidrè / Neilà / Selichot / Musaf / shofar;
P = piyyutim / canti sinagogali romani; Luogo = Tempio Maggiore / Tempio Spagnolo / Roma / רומא;
Rito = rito italiano / nusach Italki / נוסח איטלקי / Roman Jewish liturgy; Chazan = chazan / hazan / cantor Rome / חזן; HE = termini ebraici.

| Fonte | RH | K | P | Luogo | Rito | Chazan | HE |
|---|---|---|---|---|---|---|---|
| **A1** ICBSA (ex Discoteca di Stato) | ● | ●● | ● | ●● | ●● | ● | – |
| **A2** Rai Teche (catalogo multimediale) | ●● | ●● | – | ●● | ● | ● | – |
| **A3** Archivi di Etnomusicologia – Accademia S. Cecilia (fondi CNSMP, Leo Levi) | ● | ●● | ●● | ●● | ●● | ● | – |
| **A4** Archivio Storico Comunità Ebraica di Roma (ASCER) | ●● | ●● | ● | ●● | ● | ●● | – |
| **A5** Fondazione CDEC (digital library) | ● | ● | ● | ●● | ● | ● | – |
| **A6** OPAC SBN (materiale sonoro) | ● | ●● | ●● | ●● | ●● | ● | – |
| **B1** National Library of Israel – National Sound Archive | ●● | ●● | ●● | ●● | ●● | ●● | ●● |
| **B2** Jewish Music Research Centre (HUJI; Anthology of Music Traditions in Israel) | ● | ● | ●● | ●● | ●● | ● | ●● |
| **B3** Registrazioni sul campo di Leo Levi (NLI, JMRC, CNSMP, Spagnolo) | ●● | ●● | ●● | ●● | ●● | ● | ●● |
| **B4** WorldCat (sound recordings) | ● | ●● | ● | ●● | ●● | ● | ● |
| **C1** Discogs | ● | ●● | ● | ●● | ●● | ●● | – |
| **C2** Internet Archive | ● | ●● | ● | ●● | ● | ● | – |
| **C3** Europeana | ● | ● | ● | ●● | ● | ● | – |
| **C4** YouTube | ●● | ●● | ● | ●● | ● | ●● | ● |
| **C5** Blog / forum di collezionisti, articoli (es. studi di F. Spagnolo, E. Piattelli) | ● | ● | ●● | ●● | ●● | ●● | ● |

Ogni termine si prova nelle tre lingue dove la fonte lo consente (catalogo italiano → IT+EN; NLI/JMRC → EN+HE; web aperto → IT+EN+HE).

## Ipotesi di lavoro (da verificare, NON sono dati)
- Il fondo di registrazioni sul campo di Leo Levi (anni '50) dovrebbe includere liturgia romana; va controllato quali nastri cadono nel 1955–1978.
- Possibili trasmissioni Rai di funzioni al Tempio Maggiore (Kippur) negli anni '60–'70.
- Possibili dischi (LP/45 giri) di canti sinagogali romani anni '60–'70, da verificare la data di registrazione (non di stampa).
- Qualsiasi pista che riconduca a Torah.it va scartata.

## Flusso
1. Fase 1 – questo piano.
2. Fase 2 – 3 subagenti in parallelo → `raw_A.md`, `raw_B.md`, `raw_C.md`.
3. Fase 3 – subagente verificatore (diverso dai ricercatori) → `verifica.md`.
4. Fase 4 – `risultati.csv`, `da_contattare.md`, messaggio finale.
Dopo ogni fase: aggiornamento di `progress.md` + commit.

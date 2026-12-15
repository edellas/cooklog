# Progress

## Fase 0 – Bootstrap ✅
- Creati `CLAUDE.md`, `.claude/skills/archivi-sonori-ebraici/SKILL.md`, `.claude/agents/verificatore.md`, `termini.md`. Commit: `bootstrap`.

## Fase 1 – Piano ✅
- `piano.md`: matrice fonte × termini, budget ricerche, flusso.

## Decisioni prese
1. **File alla radice del repository** (come da istruzioni), anche se il repo è quello dell'app `cooklog`: tutto il lavoro è sul branch `claude/brave-albattani-b8lagi`, non tocca il codice dell'app.
2. **Rete**: l'ambiente Default bloccava i siti degli archivi (nli.org.il, opac.sbn.it, discogs.com, archive.org…). Ho creato un ambiente personale separato, "Archivi sonori ebraici (ricerca)", con solo 20 host di archivi/cataloghi, e la sessione è passata lì (approvato). Il Default è rimasto invariato.
3. **Budget ricerche**: A 16, B 16, C 18, riserva ~10. Le aperture dirette di URL non contano come ricerche.
4. **Verificatore**: definito in `.claude/agents/verificatore.md`. Se il tipo di agente non risulta registrato nella sessione in corso, uso un agente generico con lo stesso identico prompt e il vincolo di usare solo apertura pagine + lettura file.

## Fase 2 – Ricerca ✅
- `raw_A.md` (12 ricerche): 31 brani della **Raccolta 052 (Leo Levi)** di S. Cecilia, Roma 11/03/1956 (Nello Pavoncello: Selichot, RH/Kippur; Guido Heller: ciclo di Kippur, probabilmente rito veneziano ashkenazita) + shofar di Rosh Chodesh 30/08/1962.
- `raw_B.md` (16 ricerche): nessun Kippur romano documentato in NLI/JMRC; segnala la raccolta Piattelli–Nataletti 1969 (fonte secondaria). Catalogo NLI bloccato da Cloudflare.
- `raw_C.md` (14 ricerche): trovata nel catalogo di S. Cecilia la **Raccolta 122 (Nataletti–Piattelli, Roma 1969)**, 157 brani, con «Kol Nedarim» e «Yom Kippur – Selichah» del 16.04.1969; video YouTube Funaro con data dubbia.
- `raw_D.md` (0 ricerche, solo aperture dirette): conferme da morasha.it (Pavoncello rav romano; Levi non registrò la liturgia ufficiale di Roma), Rai Teche e ASCER senza materiali online, contatti.
- `voci_consolidate.md`: 12 voci + 1 segnalazione a parte, doppioni fusi.
- **Ricerche web totali: 42/60.**

## Decisioni prese (fase 2)
5. Aggiunti 5 host all'ambiente di ricerca (www.teche.rai.it, romaebraica.it, morasha.it, www.iemj.org, online.fliphtml5.com) perché i siti reindirizzavano lì (approvato).
6. **Granularità**: una riga per brano quando il catalogo nomina esplicitamente Kippur/RH/Selichot ed è plausibilmente rito romano. Una riga per gruppo di brani della stessa sessione per il resto (priorità 2, attribuzioni incerte, Heller).
7. B01 (Piattelli–Nataletti) è fusa con C01/C02: è la stessa raccolta.
8. CD Leo Levi tr.14/22 (C03) fusi con i brani di Heller (A19, A23/A24): stessa sessione dell'11/03/1956, stessa segnatura Y153.
9. Scartati in consolidamento: B02/B03 (1954), Angelina Rocca (canti domestici, non tefillot), Y134 (1954), LP EDIPAN (1979), spartito 1967.
10. Segnalazione a parte (Elio Polacco, Ferrara 1958): resta nel CSV con prefisso «X» e nota «SEGNALAZIONE A PARTE», perché le colonne sono fisse.
11. Nessuna ricerca web extra: le ultime ricerche di tutti i gruppi erano improduttive.

## Fase 3 – Verifica ✅
- Verificatore indipendente (agente `verificatore`, solo WebFetch e Read) → `verifica.md`.
- Esito: **confermate** V01–V06, V08–V11 (catalogo S. Cecilia con data e luogo espliciti); **declassata** V13 (RAI 1965, solo data di trasmissione → bassa); **scartate** V07 (Heller, rito veneziano ashkenazita secondo il booklet del CD), V12 (YouTube Funaro, nessuna fonte per «5718»), X01 (Polacco a Ferrara, attribuito dall'UCEI a Bruno Polacco di Venezia).
- Correzioni da applicare: V05 n.0563 «mancante al riscontro»; V10 senza n.054 (Kol beruè, preghiera quotidiana); V11 senza 140–143 (zemirot e canti della Haggadà, non tefillot); V06 = suono di shofar, non tefillà.

## Decisioni prese (fase 3)
12. WebFetch qui non risolveva il DNS degli archivi. Ho scaricato con curl le pagine da verificare in copie testuali non modificate (fuori dal repository, in scratchpad) e il verificatore le ha lette con Read, dopo aver provato WebFetch. Il suo perimetro di strumenti (WebFetch + Read) è rimasto invariato.
13. Durante la verifica ho trovato l'inventario UCEI/IEMJ (raw_D §D5) e ho passato al verificatore la nuova voce V13 e la controprova su X01, invece di inserirle io direttamente.
14. Il CSV contiene solo le voci confermate o declassate. Le voci scartate restano documentate in `verifica.md`.

## Fase 4 – Consegna ✅
- `risultati.csv`: 11 voci (alta 10, media 0, bassa 1), ordinate per affidabilità e poi per data. Gli id mantengono la numerazione di `voci_consolidate.md`: mancano V07, V12 e X01, che sono state scartate (motivi in `verifica.md`).
- `da_contattare.md`: 8 enti con contatto e bozza di email in italiano (S. Cecilia, Rai Teche, ASCER, UCEI/IEMJ, JMRC, NLI, ICBSA, IBIMUS), più persone da raggiungere e cataloghi da consultare a mano.
- Ricerche web totali: **42/60**.

## Decisioni prese (fase 4)
15. Nel CSV, «accesso» = «in sede» per S. Cecilia (online c'è solo un estratto di 40''), «su richiesta» per la RAI.
16. Date in formato ISO (AAAA-MM-GG). Le voci di gruppo riportano le date per sottogruppo.
17. Nessuna voce «media»: le fonti secondarie (Troìa/JMRC) sono state superate dal catalogo d'archivio, che dà data e luogo espliciti.

## Cosa resta (fuori dal perimetro di questa sessione)
- Ascolto in sede dei brani di S. Cecilia per confermare il rito romano (Pavoncello) e la collocazione liturgica (Raccolta 122, nn.037–073 e 112–127).
- Risposte di Rai Teche (V13) e di NLI (nastri Levi «Y» romani dopo il 1954).
- Discogs, WorldCat e OPAC SBN da interrogare a mano nel browser.

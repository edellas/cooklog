# raw_C – Gruppo C (discografia e web aperto)

Censimento: registrazioni audio di tefillot della Comunità Ebraica di Roma (minhag benè Romì / rito italiano) **registrate** tra 1955-01-01 e 1978-12-31.
Ricercatore: subagente C. Data della ricerca: 2026-12-15.
Regole applicate: Torah.it e derivati esclusi (non citati); "n.d." per i campi mancanti; conta solo la data di registrazione; ogni dato con URL.

**Sintesi.** Il risultato principale è la **Raccolta 122 (Giorgio Nataletti – Elio Piattelli, Roma, 1969)** degli Archivi di Etnomusicologia dell'Accademia Nazionale di Santa Cecilia: 157 brani di liturgia ebraica romana, con data e località (Roma) brano per brano, tra cui *Kol Nedarim* e *Yom Kippur – Selichah* (16.04.1969). La pista è emersa da una fonte secondaria (la biografia di Elio Piattelli scritta da P. Troìa e pubblicata dal JMRC), poi l'ho verificata nel catalogo online di Santa Cecilia. **Probabile sovrapposizione con il Gruppo A (fonte A3).** Non ho trovato nessun LP o 45 giri con data di registrazione documentata nel periodo: Discogs non è interrogabile da questo ambiente (vedi sezione 4).

---

## 1. Registro ricerche

### 1a. Ricerche web (WebSearch): 14 usate su 18

| # | Query (testo esatto) | Esito (1 riga) |
|---|---|---|
| 1 | `discogs "canti" "rito italiano" ebraici LP Roma sinagoga` | Nessuna pagina Discogs pertinente. È emersa la scheda JMRC "Canti liturgici di rito italiano" (1967, *Scores*) e il CD Leo Levi (AMTI CD 0102). |
| 2 | `"Canti del Tempio Maggiore di Roma" disque OR disco OR LP enregistrement` | Solo il libro+CD Gangemi del 2021 (fuori periodo). Nessun disco d'epoca. |
| 3 | `"Elio Piattelli" canti liturgici rito italiano registrazione disco coro Tempio Maggiore` | **Novità:** biografia JMRC di Piattelli: registrazioni Nataletti–Piattelli del 1969 (150 canti romani) e LP EDIPAN del 1979. |
| 4 | `site:discogs.com "liturgici ebraici" OR "canti ebraici" OR "musica ebraica" Roma sinagoga` | Nessun risultato su discogs.com. |
| 5 | `storico chazan del Tempio Maggiore di Roma anni '60 '70 voce registrazione Kippur Neilà` | Nessuna registrazione nuova. Ha confermato solo Piattelli e il JMRC. |
| 6 | `LP anni '60 '70 "Tempio Israelitico" Roma coro canti sinagogali disco 33 giri discogs OR ebay` | Solo un LP di Firenze del 1981 (archivio FAU, host non raggiungibile). Niente su Roma. |
| 7 | `LP "Jews of Rome" OR "Jewish music of Rome" OR "Roman Jewish" liturgy recorded synagogue Rome cantor 1960s record album` | Nessun LP romano. Solo risultati generici (Folkways Londra, RCA). |
| 8 | `חזן רומא נוסח איטלקי הקלטה יום כיפור בית הכנסת הגדול ברומא תקליט` | È emerso lo "Song of the Month" JMRC (ottobre 2022) su *Elohim hashivenu*: registrazione romana del 1954, fuori periodo. |
| 9 | `"chazzanim" OR "chazanim" romani Novecento Tempio Maggiore voce storica hazan Roma ricordo registrazione` | Nome del hazan Aldo Efrati, dalla sintesi di ricerca di una pagina morasha.it (host non raggiungibile). |
| 10 | `"Edipan" "Canti liturgici ebraici" OR "rito italiano" Funaro Piattelli LP` | Nessuna scheda discografica dell'LP EDIPAN. |
| 11 | `Folkways OR UNESCO OR "Ducretet" OR "Chant du Monde" LP Italian synagogue chant Rome "Italian rite" recorded 1950s 1960s Leo Levi disc` | Nessun LP d'epoca. Solo il CD Leo Levi (2001). |
| 12 | `ritrovata registrazione nastro Kippur OR Neilà OR "Kol Nidrè" Tempio Maggiore Roma "anni Sessanta" OR "anni Settanta" voce chazan` | Niente di nuovo. |
| 13 | `Nataletti Piattelli 1969 raccolta canti liturgici ebraici romani Archivi di Etnomusicologia Santa Cecilia raccolta numero` | Nessuna segnatura dal web. L'ho poi trovata direttamente nel catalogo di Santa Cecilia (Raccolta 122). |
| 14 | `"Vittorio Della Rocca" OR "Cesare Eliseo" chazan OR hazan OR rabbino Roma Tempio` | Notizie biografiche su rav Vittorio Della Rocca, da sintesi di ricerca (pagine morasha.it e JTA non aperte). |

Mi sono fermato a 14 ricerche: le ultime ricerche web (10, 11, 12, 14) non hanno portato discografia nuova, e la pista utile si è chiusa nel catalogo di Santa Cecilia.

### 1b. URL e API aperti direttamente (non contano come ricerche)

Nota tecnica: lo strumento WebFetch falliva con errore DNS anche per host consentiti (es. jewish-music.huji.ac.il). Ho quindi letto tutte le pagine con `curl` dagli host consentiti dall'ambiente.

**Internet Archive – API advancedsearch (6 chiamate)**
1. `(Kippur OR "Kol Nidre" OR "Rosh Hashana") AND (Roma OR Rome OR italian OR italiano)`, sul testo pieno: 144 risultati, tutti rumore (OCR di giornali).
2. `mediatype:(audio OR etree OR movies) AND (Kippur OR … OR cantor OR hazan) AND (Roma OR … )`: 1263 risultati, rumore (lezioni del Kolel Torà Roma 2016-18, notiziari).
3. Ricerca su title/subject (Kippur, Kol Nidre, Selichot, sinagogali, Piattelli, cantorial…) AND Italia/Roma: 38 risultati, nessuno pertinente (lezioni moderne, podcast Mosaico del 2021).
4. `title/description: "Leo Levi", Piattelli, "rito italiano", "Italian rite", "Tempio Maggiore"… AND mediatype audio/movies`: 9 risultati; un solo item romano, "lekha-dodi-italian" del 2022 (moderno).
5. Ricerca su sinagoga/synagogue/"chants hebraiques" + Italia, e collezioni 78rpm/LP: 74 risultati, nessuno pertinente.
6. Ricerca su Piattelli, Funaro, Efrati, Nataletti, Toaff, "Scola Tempio", "minhag italiani": 286 risultati, solo omonimie.
→ **Internet Archive: nessuna registrazione pertinente.**

**Europeana – API Search/Record (wskey pubblica `api2demo`)**
7. Search `(sinagoga OR synagogue OR ebraico … OR hazzan) AND (Roma OR Rome OR Italia …)` con TYPE:SOUND: 89 risultati, nessuno romano pertinente.
8. Record BNCR "Jewish music" (LP 33 giri, 1971), `oai:bncrm.librari.beniculturali.it:disco/BVE0312194/1`: nessun dettaglio sul contenuto. https://www.europeana.eu/item/2048024/Athena_Plus_ProvidedCHO_Biblioteca_nazionale_centrale_di_Roma_oai_bncrm_librari_beniculturali_it_disco_BVE0312194_1
9. Record BnF "Musique de la Bible – Cantillation des livres de la Bible" (Lumen AMS8, disco del 1962, BnF B-13026). Contiene «Genèse I, 1-5 (Italie, Rome) / J. ELISAO». È cantillazione, non tefillà; data di registrazione n.d. https://www.europeana.eu/item/9200516/ark__12148_bpt6k8814543j
10. Search `("sinagoga di Roma" OR "Tempio israelitico" OR kippur OR "kol nidre" …)` con TYPE:SOUND/VIDEO: 92 risultati. Solo 78 giri del **Coro del Tempio Israelitico di Milano** (Durium, anni '30) e un cinegiornale Luce del 1947. Fuori ambito.
11-12. Record dei due 78 giri Durium (IT-DDS0000044383000000, IT-DDS0000044386000000): Milano, 1900-1950 / 1931-1940. Fuori ambito.

**YouTube** (pagine di risultati lette via curl, circa 15 ricerche interne; dopo una decina di richieste YouTube ha iniziato a rispondere con la pagina "sorry" di Google)
13. "Kippur Tempio Maggiore Roma registrazione storica", "Neilà Roma Tempio Maggiore", "Kol Nidrè rito italiano Roma", "canti liturgici ebraici di rito italiano LP 1979", "Archivio Luce sinagoga Roma ebrei festa", "Archivio Luce Kippur", "Archivio Luce capodanno ebraico Roma", "Settimana Incom tempio israelitico Roma", "Aldo Efrati", "Aldo Efrati hazan Roma", "Efrati chazan Tempio Maggiore", "Elio Toaff canta preghiera registrazione", "rito italiano benè romì registrazione storica", "Vittorio Della Rocca rav canto". Esito: un video con indicazione di data ambigua (voce C04). Cinegiornali Luce sulla sinagoga di Roma solo del 1935, 1947, 1948 e 1951 (fuori periodo). Tutto il resto è moderno.
14. Pagine video lette: `EkRgnGW2iis` ("Jews of Rome Italy Yom Kippur end liturgy beautiful choir", canale J. Davidi, caricato il 2 ott 2017, nessuna descrizione né data di registrazione: scartato). Le descrizioni di `lea5_9ollUI` (intervista a Vittorio Della Rocca, vedi sez. 5) e di `CjKSmk48wIM` le ho lette solo nei risultati di ricerca YouTube. La pagina di `EJsO0Z9DxFo` è stata bloccata (pagina "sorry"); titolo e autore confermati via oEmbed: https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=EJsO0Z9DxFo&format=json
15. Un video su Hoshanà Rabbà al Tempio Maggiore, senza data di registrazione, è stato **scartato e non viene citato**: la descrizione rimanda alla fonte esclusa per regola.

**Discogs**
16. `https://www.discogs.com/search/?q=canti+liturgici+ebraici&type=all`: HTTP 403 (challenge Cloudflare "Just a moment…").
17. `https://api.discogs.com/database/search?q=canti+liturgici+ebraici`: HTTP 401 "You must authenticate to access this resource."

**Jewish Music Research Centre (jewish-music.huji.ac.il)**
18. https://jewish-music.huji.ac.il/en/content/canti-liturgici-di-rito-italiano-liturgical-chants-italian-rite (= /en/node/20489): scheda "Canti Liturgici di rito italiano", *Material type: Scores*, 1967, "Place of Recording: Rome". Vedi sez. 2b.
19. https://jewish-music.huji.ac.il/en/node/19266: CD AMTI CD 0102 (Leo Levi). Voce C03.
20. https://jewish-music.huji.ac.il/media/4496/download/: booklet PDF del CD (scansione, 48 pagine; lette le pp. 9-28 in inglese). Voce C03 e attribuzioni liturgiche in C01.
21. https://jewish-music.huji.ac.il/content/elio-piattelli: biografia di Elio Piattelli (di Pasquale Troìa). Pista per C01/C02 e LP del 1979.
22. https://jewish-music.huji.ac.il/media/2418/download: versione italiana PDF della stessa biografia (5 pp.).
23. https://jewish-music.huji.ac.il/en/content/22951: Song of the Month, ottobre 2022 (*Elohim hashivenu*). Rabbi Marco Moshe Vivanti, Roma, «recorded in 1954»: fuori periodo.
24. https://jewish-music.huji.ac.il/node/21466 (Consolo 1892, spartito) e https://jewish-music.huji.ac.il/en/content/italian-jewish-musical-memory-recordings-leo-levi (articolo di Spagnolo, 2003): solo bibliografia.
25. Ricerca interna JMRC (`/en/search?keys=…`, `/en/search/node?keys=…`): HTTP 403.

**Wikipedia**
26. https://en.wikipedia.org/wiki/Leo_Levi e https://it.wikipedia.org/wiki/Leo_Levi: contesto (raccolte Levi a Santa Cecilia e alla NLI). Nessuna data nuova.

**ICBSA**
27. http://www.icbsa.it/Etnomusica/mobile/index.html (link citato da Troìa): connessione chiusa dal proxy (ws_closed_mid_exchange). Non accessibile.

**Accademia Nazionale di Santa Cecilia – Bibliomediateca, catalogo Etnomusicologia** (pista di C01/C02, verificata qui)
28. Ricerca raccolte (POST `cms.find`, level=recordgrp, testo libero "Piattelli"): 1 risultato, «122, Giorgio Nataletti, Elio Piattelli, 1969 - 1969».
29. Scheda raccolta 122: https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta
30. Elenco brani (JSON usato dalla pagina): https://bibliomediateca.santacecilia.it/bibliomediateca/getBraniData?numDoc=13751&perpage=200&qrId=&region=Lazio → 157 brani.
31. Le 157 schede brano (`…&level=brano&physDoc=13752…13990`): lette tutte. Tutte riportano «Località: Roma».
32. Tentativo di ascolto dell'anteprima (`/etno_0/ANSC…mp3`): HTTP 404 fuori dal player. Ascolto online non verificato.

---

## 2. Voci trovate

Legenda della colonna "pertinenza" nelle tabelle:
- [T] = la festività è esplicita nel titolo di catalogo.
- [L] = collocazione liturgica tratta dal booklet del CD Leo Levi (https://jewish-music.huji.ac.il/media/4496/download/), che commenta lo stesso testo in altre tradizioni italiane.
- [R] = attribuzione del ricercatore in base al testo (da verificare all'ascolto).
- [?] = incerta.

### C01 – Raccolta 122 (Nataletti–Piattelli), Roma 1969: brani di Rosh haShanà e Kippur (PRIORITÀ 1)
- **titolo:** Raccolta 122. Raccoglitore: «Giorgio Nataletti, Elio Piattelli». Brani di Rosh haShanà / Kippur / Selichot (vedi tabella). Fonte: https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta
- **festività:** Kippur (esplicito: n. 043 «Kol Nedarim», n. 056 «Yom Kippur – Selichah»). Rosh haShanà e Neilà da fonte [L]. Altri probabili [R]. Vedi tabella.
- **tefillà:** Kol Nidrè (043); Selichot (056 e altri [R]); piyyutim di Rosh haShanà (037, 039 [L]); Shofarot (040, 041 [R]); Neilà (073 *El nora*, 039 [L]); Avinu malkenu (072).
- **data_registrazione:** **16.04.1969** (brani 030-032, 036-064) e **17.04.1969** (brani 065-089). Per i brani 033-035 il catalogo riporta solo «1969 - 1969».
- **fonte_data:** schede brano del catalogo Santa Cecilia, es. Kol Nedarim: https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13874 ; Yom Kippur – Selichah: https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13887 ; scheda raccolta («Data: 1969 - 1969»): https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta
- **officiante:** non si tratta di una funzione ma di esecuzioni registrate per documentazione (vedi note). Per i singoli brani il catalogo identifica come esecutori **Rav Vittorio Della Rocca** e/o **Cesare Eliseo** (vedi tabella). Gli altri brani sono «voce maschile», esecutore n.d.
- **esecutori:** come sopra. Le schede riportano: «L'identificazione del cantore è stata eseguita da Edoardo Della Seta, Chazim [sic] della Sinagoga di Roma» (es. https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13885).
- **luogo:** Roma («Località: Roma; Regione: Lazio» in ogni scheda). Edificio/sala: n.d.
- **ente:** Accademia Nazionale di Santa Cecilia – Bibliomediateca, Archivi di Etnomusicologia. Contatti: Viale de Coubertin, 00196 Roma, T +39 06 80242501 (piè di pagina di https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta).
- **segnatura:** Raccolta 122, brani n. 030-089 (numerazione del catalogo). ID dei file digitali, dal JSON https://bibliomediateca.santacecilia.it/bibliomediateca/getBraniData?numDoc=13751&perpage=200&qrId=&region=Lazio: 037 → ANSC00013864; 039 → ANSC00013866; **043 (Kol Nedarim) → ANSC00013870**; 054 → ANSC00013881; **056 (Yom Kippur – Selichah) → ANSC00013883**; 073 → ANSC00013901.
- **formato_originale:** n.d. (il catalogo online non lo indica).
- **link:** https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta ; https://bibliomediateca.santacecilia.it/bibliomediateca/getBraniData?numDoc=13751&perpage=200&qrId=&region=Lazio ; schede brano in tabella. Fonte secondaria che ha portato alla pista: https://jewish-music.huji.ac.il/content/elio-piattelli e https://jewish-music.huji.ac.il/media/2418/download.
- **accesso:** in sede / su richiesta. Il catalogo mostra un pulsante «ascolta il brano» (anteprima), ma il file non è raggiungibile fuori dal player (HTTP 404): ascolto online **non verificato**.
- **affidabilità:** **alta**. È un catalogo d'archivio con data (giorno) e località espliciti per ogni brano. La collocazione liturgica dei singoli brani [L]/[R] resta invece da verificare all'ascolto.
- **note:**
  - Troìa scrive: «Nel 1969, in collaborazione con l'etnomusicologo italiano Giorgio Nataletti (1907-1972), raccoglie 150 brani di canti liturgici romani … (Annuario 1970 dell'Accademia Nazionale di Santa Cecilia, 106-107)». Riferisce anche che una pre-catalogazione è stata fatta da Walter Brunetto e che è in preparazione una pubblicazione Brunetto–Troìa (Squilibri, collana AEM). Fonte: https://jewish-music.huji.ac.il/media/2418/download p. 2; https://jewish-music.huji.ac.il/content/elio-piattelli.
  - Le date (aprile 1969) non coincidono con Rosh haShanà/Kippur. È una mia deduzione: si tratta di esecuzioni documentarie fuori dal contesto della funzione, non di riprese dal vivo.
  - Ogni brano «è preceduto da una sigla alfanumerica pronunciata dal personale addetto alla registrazione» (note di catalogo).
  - **Sovrapposizione probabile con il Gruppo A (A3, Archivi di Etnomusicologia).** Va unificata in un'unica voce in fase di consolidamento.
  - Cesare Eliseo è anche l'esecutore del tr. 7 del CD Leo Levi (Bereshit, «Rome, Feb. 22, 1954»), https://jewish-music.huji.ac.il/media/4496/download/ p. 13.

| n. | titolo (catalogo) | data | esecutore (catalogo) | pertinenza | scheda |
|---|---|---|---|---|---|
| 030 | Hazan yeshayahu | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13861 |
| 031 | Kohanim halevim | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13862 |
| 032 | Tefillah - Hannavi | 16.04.1969 | Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13863 |
| 033 | Go alenu | 1969 - 1969 | Cesare Eliseo | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13864 |
| 034 | Imloch | 1969 - 1969 | Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13865 |
| 035 | Keter Itenu | 1969 - 1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13866 |
| 036 | Ti amta Or Bakodesh | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13867 |
| 037 | Achot ketanà | 16.04.1969 | n.d. | Rosh haShanà (sera) [L] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13868 |
| 038 | LeDavid Mizmor | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13869 |
| 039 | Et Shaare Razon | 16.04.1969 | n.d. | Rosh haShanà / Neilà [L] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13870 |
| 040 | Adonai be kol shofar | 16.04.1969 | n.d. | prob. Rosh haShanà (Shofarot) [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13871 |
| 041 | Kol yoshe vel tevel | 16.04.1969 | n.d. | prob. Rosh haShanà (Shofarot) [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13872 |
| 042 | Shemà koli | 16.04.1969 | n.d. | prob. Selichot/Kippur [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13873 |
| 043 | Kol Nedarim | 16.04.1969 | n.d. | Kippur – Kol Nidrè [T] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13874 |
| 044 | Wehu rachum | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13875 |
| 045 | Shemà Israel | 16.04.1969 | Cesare Eliseo | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13876 |
| 046 | Ahavta tzedek | 16.04.1969 | Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13877 |
| 047 | Ya ale Tachanunenu Me erev | 16.04.1969 | n.d. | prob. Kippur sera [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13878 |
| 048 | Elohenu ve Elohe Avotenu | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13879 |
| 049 | Delatecha Allaila | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13880 |
| 050 | El melech Yoshev | 16.04.1969 | n.d. | prob. Selichot/Kippur [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13881 |
| 051 | Israel | 16.04.1969 | Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13882 |
| 052 | Canto religioso | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13883 |
| 053 | Selach Na | 16.04.1969 | n.d. | prob. Selichot/Kippur [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13884 |
| 054 | Kol beruè | 16.04.1969 | Rav Vittorio Della Rocca | possibile Rosh haShanà [L] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13885 |
| 055 | Canto religioso | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13886 |
| 056 | Yom Kippur - Selichah | 16.04.1969 | n.d. | Kippur – Selichà [T] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13887 |
| 057 | Kadosh addir ba aliyato | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13888 |
| 058 | Umevi Goel | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13889 |
| 059 | Chachanim | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13890 |
| 060 | Zochreno lehayim | 16.04.1969 | n.d. | prob. RH/Kippur (Amidà dei 10 giorni) [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13891 |
| 061 | Ve-atta kadosh yoshev tehillot Yisrael | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13892 |
| 062 | En aroch elecha | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13893 |
| 063 | Attah KeRachum Selach Lanu | 16.04.1969 | n.d. | prob. Selichot/Kippur [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13894 |
| 064 | Le-Yoshev tehillot | 16.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13895 |
| 065 | Hamon rachamecha | 17.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13896 |
| 066 | Canto religioso | 17.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13897 |
| 067 | Kisacha nachon | 17.04.1969 | Cesare Eliseo | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13898 |
| 068 | Barechi Nafshi | 17.04.1969 | n.d. | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13900 |
| 069 | Yashen Al teradam | 17.04.1969 | n.d. | poss. Selichot/RH [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13901 |
| 072 | Avinu malkenu | 17.04.1969 | n.d. | prob. RH/Kippur [R] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13904 |
| 073 | El Nora | 17.04.1969 | n.d. | Neilà di Kippur [L] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13905 |
| 085 | Ki Shem Adonai Ekra | 17.04.1969 | Cesare Eliseo - Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13918 |
| 088 | Imloch: Mizmor leDavid | 17.04.1969 | Cesare Eliseo - Rav Vittorio Della Rocca | incerta [?] | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13921 |

### C02 – Raccolta 122 (Nataletti–Piattelli), Roma 1969: altri brani (PRIORITÀ 2)
- **titolo:** Raccolta 122, brani 001-029 e 090-157. Fonte: https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta ; elenco: https://bibliomediateca.santacecilia.it/bibliomediateca/getBraniData?numDoc=13751&perpage=200&qrId=&region=Lazio
- **festività:** per titolo (mia lettura, [R]): Shabbat e liturgia quotidiana (001-029: *Mizmor leDavid*, *Ana bekoach*, *Lekhah dodi* ×2, *Barekhù*, *Maariv*, *Yitgadal* ×6, *Alenu*, *Yom hashishi*, *Nishmat*, *Yotzer*, *Magen Avraham*, *Atà horeta*, *Ki shem*, cantillazione: *Bereshìt barà Elohim*, *Elleh toledot Noah*, *Vaichi Avram*). Poi Chanukkà e Purim (090-093). Tishà beAv (094-111: *Lemì evkè*, *Ekhà*, *Al naharot Bavel*…). Pesach – Haggadà (130-143, compresi *Uno chi sa* e *Un capretto (la crava)*, titoli in italiano nel catalogo). Zemirot e ciclo della vita (140-157).
- **data_registrazione:** «1969 - 1969» (001-029); **23.04.1969** (090-132); **24.04.1969** (133-157).
- **fonte_data:** schede brano, es. https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13752 (n. 001, «1969 - 1969»), https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13926 (n. 093 *Koree Megillah*, 23.04.1969), https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13973 (n. 140 *Tzur Mishelo Achalnu*, 24.04.1969).
- **officiante / esecutori:** Rav Vittorio Della Rocca (41 schede), Cesare Eliseo (18), entrambi (4). Gli altri «voce maschile» n.d. Conteggio fatto sulle schede 001-029 e 090-157.
- **luogo:** Roma (tutte le schede). **ente:** Accademia Nazionale di Santa Cecilia. **segnatura:** Raccolta 122, brani 001-029 e 090-157.
- **formato_originale:** n.d. **accesso:** in sede / su richiesta (anteprima online non verificata).
- **affidabilità:** alta (date e località); attribuzione liturgica [R].
- **note:** nella sessione del 23.04.1969 c'è un blocco di **possibili Selichot / digiuni / Kippur** (attribuzione [R], incerta: la sessione contiene soprattutto Tishà beAv). Tra questi il n. 126 «Yafuzu oyeve ha», cioè lo stesso piyyut che la voce C04 dice recitato «at the end of Kippur». Elenco:

| n. | titolo (catalogo) | data | esecutore (catalogo) | scheda |
|---|---|---|---|---|
| 112 | Lechu venashuva | 23.04.1969 | Cesare Eliseo | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13945 |
| 113 | Anna bekor enu | 23.04.1969 | Rav Vittorio Della Rocca | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13946 |
| 114 | Annà Keav | 23.04.1969 | Rav Vittorio Della Rocca | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13947 |
| 115 | Eloheinu velohei avotenu | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13948 |
| 116 | Anenu elohei Avraham | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13949 |
| 117 | Adonai assè | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13950 |
| 119 | Shochene battè homer | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13952 |
| 122 | Atanu lehallot panecha | 23.04.1969 | Cesare Eliseo | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13955 |
| 124 | Shomer Israel | 23.04.1969 | Rav Vittorio Della Rocca | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13957 |
| 125 | Teanu ve teateru | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13958 |
| 126 | Yafuzu oyeve ha | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13959 |
| 127 | El melech al kol melachim | 23.04.1969 | n.d. | https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?numDoc=21&munu_str=0_1_0_5&pflag=personalizationFindEtnomusicologia&level=brano&physDoc=13960 |

### C03 – CD «Italian Jewish Musical Traditions from the Leo Levi Collection (1954-1961)»: tracce registrate a Roma nel 1956 (FUORI RITO / PRIORITÀ 2, borderline)
- **titolo:** Italian Jewish Musical Traditions from the Leo Levi Collection (1954-1961), Anthology of Music Traditions in Israel vol. 14, ed. Francesco Spagnolo. Fonte: https://jewish-music.huji.ac.il/en/node/19266
- **festività / tefillà (tracce nel periodo e registrate a Roma):**
  - tr. 5 *Tzur mishelo akhalnu*: zemirot di Shabbat, non è una tefillà.
  - tr. 14 *Shofet kol haaretz*: selichà. Il booklet dice: «adopted … by the Italian ritual for Rosh Hashanah», ma questa è una «Venetian Ashkenazi version».
  - tr. 22 *Yigdal*: melodia veneziana ashkenazita per Pesach.
- **data_registrazione:** tr. 5 «Rome, March 3, 1956»; tr. 14 e tr. 22 «Rome, March 11, 1956».
- **fonte_data:** booklet https://jewish-music.huji.ac.il/media/4496/download/, p. 13 (tr. 5), p. 15 (tr. 14), p. 17 (tr. 22). Pagine del PDF 36, 34 e 32.
- **officiante:** n.d. (registrazioni sul campo di Leo Levi). **esecutori:** tr. 5 Angelina Rocca Meghnagi; tr. 14 e 22 Guido Heller (booklet, stesse pagine).
- **luogo:** Roma (booklet). **ente:** Jewish Music Research Centre (HUJI) e Accademia Nazionale di Santa Cecilia (edizione 2001). Originali alla National Library of Israel (numeri Y) e a Santa Cecilia (Wikipedia it, https://it.wikipedia.org/wiki/Leo_Levi).
- **segnatura:** CD AMTI CD 0102. Tr. 5 «XXXVII:2/D14 – Y1502»; tr. 14 «XXXV:2/D13 – Y153»; tr. 22 «XXXV:7/D13 – Y153» (booklet).
- **formato_originale:** n.d. (CD del 2001; originali su nastro di Leo Levi, formato non indicato nelle pagine lette).
- **link:** https://jewish-music.huji.ac.il/en/node/19266 ; https://jewish-music.huji.ac.il/media/4496/download/
- **accesso:** online. La pagina JMRC rimanda all'ascolto su Spotify («Listen on Spotify») e al booklet online. CD in commercio.
- **affidabilità:** alta per data e luogo (edizione scientifica con segnature d'archivio). **Pertinenza bassa:** non è rito romano (tr. 14 e 22) oppure non è tefillà (tr. 5).
- **note:** le altre tracce romane del CD sono **fuori periodo**: tr. 4 *Qiddush*, tr. 11 *Havdalah* e tr. 38 *Bar Yohai* (Cesare Tagliacozzo con Elio Polacco, Giovanni Moscati, Alberto Fatucci, «Rome, Feb. 28, 1954»); tr. 7 *Bereshit* (Cesare Eliseo, «Rome, Feb. 22, 1954») (booklet pp. 13-14, 26). Nessuna traccia di Rosh haShanà/Kippur di rito romano.

### C04 – YouTube «Yafutzu Oyvekha – Rav Alberto Funaro» (data dubbia)
- **titolo:** «Yafutzu Oyvekha - Rav Alberto Funaro». Canale: Jeffrey R. Woolf. Fonte: https://www.youtube.com/watch?v=EJsO0Z9DxFo (titolo e autore confermati via oEmbed: https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=EJsO0Z9DxFo&format=json)
- **festività:** Kippur. **tefillà:** piyyut alla chiusura di Kippur. Descrizione letta nei risultati di ricerca YouTube: «Piyyut recited in the Tempio Maggiore, Rome at the end of Kippur (5718).»
- **data_registrazione:** **n.d.** La descrizione riporta «(5718)». Kippur 5718 cade nel 1957 (conversione di calendario), ma vedi note.
- **fonte_data:** solo la descrizione del video (stesso URL).
- **officiante:** Rav Alberto Funaro (dal titolo). **esecutori:** n.d. **luogo:** Tempio Maggiore, Roma (dalla descrizione). **ente:** n.d. (caricamento privato). **segnatura:** n.d. **formato_originale:** n.d.
- **link:** https://www.youtube.com/watch?v=EJsO0Z9DxFo
- **accesso:** online.
- **affidabilità:** **bassa** (attribuzione non documentata).
- **note:**
  - Alberto Funaro risulta solista nel 1979 (LP EDIPAN, https://jewish-music.huji.ac.il/media/2418/download p. 3: «Nel 1979 con la voce solita di rav Alberto Funro…»). Risulta «hazan of Rome» nel 2011 (descrizione del video https://www.youtube.com/watch?v=CjKSmk48wIM). Una registrazione del 1957 è quindi poco plausibile: «5718» potrebbe essere un refuso per 5778 (2017). Il video è stato caricato circa 8 anni fa: la data di caricamento non conta.
  - Lo stesso piyyut compare nella Raccolta 122, n. 126 (23.04.1969), vedi C02.
  - Da tenere solo come pista: va chiesta la data all'autore del caricamento.

### 2b. Esaminati e scartati (con motivo)
- **JMRC "Canti Liturgici di rito italiano (Liturgical Chants of the Italian Rite)", 1967**: https://jewish-music.huji.ac.il/en/content/canti-liturgici-di-rito-italiano-liturgical-chants-italian-rite. La scheda dice «Material type: Scores», «Place of Recording: Rome, Italy», «Conducted by the choral master of the Great Synagogue of Rome». È quasi certamente la raccolta di **trascrizioni** di Piattelli, «Edizioni De Santis, Roma 1967» (https://jewish-music.huji.ac.il/content/elio-piattelli), quindi non una registrazione. Se B la riportasse come registrazione, va riclassificata.
- **LP «Canti liturgici ebraici di rito italiano», Edizioni Musicali EDIPAN, Roma**: https://jewish-music.huji.ac.il/media/2418/download p. 3: «Nel 1979 con la voce solita di rav Alberto Funro e con la sua revisione musicale registra 33 canti …». La registrazione è del **1979, quindi fuori periodo**. Etichetta e numero di catalogo n.d. Discogs non è consultabile.
- **«Canti del Tempio Maggiore di Roma» (Gangemi, 2021-2024, con CD)**: moderno (sintesi della ricerca web n. 2; pagina iemj.org non raggiungibile).
- **Elohim hashivenu, Rabbi Marco Moshe Vivanti, Roma**: «recorded in 1954», fuori periodo (https://jewish-music.huji.ac.il/en/content/22951).
- **78 giri Durium del Coro del Tempio Israelitico di Milano** (V. Campagnano, V. Veneziani): Milano, anni '30 (Europeana, voci 11-12 del registro).
- **Cinegiornali Luce sulla sinagoga di Roma** (YouTube, Archivio Luce Cinecittà): 1935, 1947, 1948, 1951. Fuori periodo.
- **YouTube «Jews of Rome Italy Yom Kippur end liturgy beautiful choir»** (https://www.youtube.com/watch?v=EkRgnGW2iis): nessuna informazione sulla data di registrazione.

---

## 3. Segnalazioni a parte (chazanim romani in altre comunità)
- **Nessuna registrazione trovata** di chazanim romani che officiano in altre comunità nel periodo 1955-1978.
- Caso inverso, solo per completezza: **Guido Heller** canta melodie della tradizione veneziana ashkenazita, registrato **a Roma** l'11.03.1956 (C03, tr. 14 e 22). Non è un chazan romano in un'altra comunità.
- Pista non verificata: il disco BnF/Lumen AMS8 «Musique de la Bible» (1962) contiene «Genèse I, 1-5 (Italie, Rome) / J. ELISAO» (https://www.europeana.eu/item/9200516/ark__12148_bpt6k8814543j). Potrebbe essere un cantore romano (forse lo stesso Cesare Eliseo di C01/C03?) registrato fuori Roma. Luogo e data non indicati. È cantillazione biblica, non tefillà.

---

## 4. Cataloghi non accessibili / da contattare
- **Discogs**: www.discogs.com risponde 403 (challenge Cloudflare). La ricerca su api.discogs.com richiede autenticazione (401). Servirebbe un token personale Discogs per l'API `database/search`. Gli endpoint `releases/{id}` sono pubblici, ma servono gli ID.
- **ICBSA – flipbook "Etnomusica"** (http://www.icbsa.it/Etnomusica/mobile/index.html#p=14, citato da Troìa): connessione chiusa dal proxy.
- **Santa Cecilia – ascolto anteprime** (Raccolta 122): i file `/etno_0/ANSC…mp3` danno 404 fuori dal player. Contatto: Bibliomediateca, Viale de Coubertin, 00196 Roma, tel. +39 06 80242501 (da https://bibliomediateca.santacecilia.it/bibliomediateca/cms.view?munu_str=0_1_0_5&numDoc=21&physDoc=13751&pflag=personalizationFindEtnomusicologia&level=raccolta). Chiedere: formato originale dei nastri, contesto della registrazione (sala, chi registrava, Discoteca di Stato/RAI?), identificazione degli esecutori «voce maschile», copia d'ascolto dei brani 037-073.
- **JMRC – ricerca interna** (`/en/search…`): 403. Contatto dalla pagina: jmrc@mail.huji.ac.il, Mandel Institute, Mount Scopus, Jerusalem (da https://jewish-music.huji.ac.il/en/node/19266).
- **Host non consentiti dall'ambiente** (pagine viste solo come titolo/sintesi nei risultati di ricerca, non lette):
  - rsa.fau.edu e djsa.dartmouth.edu (Judaica Sound Archives: album 36531, 57539 «Canti del Tempio Israelitico di Firenze» 1981, 42359 «Canto a Israel», 36116, 56424, 14966);
  - iemj.org (scheda Piattelli, «Canti del Tempio Maggiore di Roma»);
  - j-italy.org («Traditional Jewish Music and Italian-Jewish Liturgical Traditions»);
  - primolevicenter.org («The Italian-Jewish Liturgy»);
  - morasha.it (articoli su Aldo Efrati e Vittorio Della Rocca);
  - avvenire.it, musicbrainz.org, discover.library.unt.edu (b7372350), archivioluce.com (catalogo Luce), folkways.si.edu.
- **web.archive.org**: bloccato dal proxy dell'ambiente (log del proxy).
- **YouTube**: dopo circa 10 richieste risponde con la pagina "sorry" di Google (rate limit). Altre pagine video vanno aperte più tardi.
- **IBIMUS – Fondo Piattelli** (44 raccoglitori; https://ibimus.eu/tour, citato in https://jewish-music.huji.ac.il/media/2418/download p. 4): host non consentito. Da contattare per eventuali nastri o appunti delle sessioni del 1969.

---

## 5. Piste non seguite (per chi continuerà)
1. **Annuario 1970 dell'Accademia Nazionale di Santa Cecilia, pp. 106-107**: relazione sulla raccolta Nataletti–Piattelli (citata in https://jewish-music.huji.ac.il/media/2418/download p. 2). Potrebbe dire dove e come fu registrata.
2. **Pubblicazione Brunetto–Troìa (Squilibri, collana AEM)** sulla raccolta 122, «work in progress» (https://jewish-music.huji.ac.il/content/elio-piattelli). Contattare Walter Brunetto / Pasquale Troìa.
3. **Ascolto dei brani 037-073 della Raccolta 122**, per confermare le attribuzioni [L]/[R] e identificare le voci «n.d.». **Edoardo Della Seta** (chazan, citato nelle schede come identificatore dei cantori) è la persona da interpellare.
4. **Rav Vittorio Della Rocca**: intervista «Vittorio Della Rocca 3 di 4» (canale Memorie Ebraiche). La descrizione recita: «Sessant'anni di lavoro nella Comunità ebraica di Roma: hazanut ed insegnamento» (https://www.youtube.com/watch?v=lea5_9ollUI). Potrebbe citare altre registrazioni.
5. **Aldo Efrati**: secondo la sintesi della ricerca n. 9 (fonte morasha.it, non aperta; affidabilità bassa) fu hazan del Tempio Maggiore per circa 40 anni, sotto rav Prato e poi rav Toaff. Cercare registrazioni sue negli archivi (ASCER, Rai Teche: Gruppo A).
6. **LP EDIPAN del 1979**: verificare sulla copertina la data effettiva di registrazione (Troìa scrive 1979; se fosse fine 1978 rientrerebbe). Anche numero di catalogo e etichetta.
7. **LP BNCR «Jewish music», 1971** (`disco/BVE0312194`): aprire la scheda SBN per vedere contenuto ed esecutori (Gruppo A, OPAC SBN).
8. **Lumen AMS8 «Musique de la Bible»** (BnF B-13026, Gallica bpt6k8814543j): verificare data e luogo della traccia «Italie, Rome / J. ELISAO».
9. **Discogs con token API**: cercare «Edipan», «Piattelli», «Funaro», «Tempio Maggiore», «rito italiano», «Coro del Tempio Israelitico».
10. **Leo Levi, 1958-61**: secondo una sintesi di ricerca (PDF UCSC sulla liturgia veneziana, non aperto), «during 1958-61 Leo Levi made a series of recordings of selections of nusach from the major Italian communities». Verificare se ci sono sessioni romane di Yamim Noraim nel catalogo NLI (Gruppo B).
11. **Archivio Luce** (archivioluce.com): cinegiornali 1955-1978 su Kippur o Rosh haShanà al Tempio Maggiore (su YouTube solo 1935-1951).

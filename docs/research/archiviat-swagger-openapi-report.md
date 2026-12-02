# Archiviat (Medinetwork): ricerca Swagger/OpenAPI, API e architettura

Data: 2026-12-01
Ambito: `archive.fondazioneilmc.it`, `archivia.donnapaola.it`
Metodo: solo fonti pubbliche, nessuna scansione, nessuna enumerazione di percorsi, nessun tentativo di accesso autenticato.

Legenda di certezza:
- **[V] Verificato**: osservato direttamente o riportato esplicitamente da una fonte citata.
- **[I] Inferenza**: deduzione ragionata da fatti verificati.
- **[H] Ipotesi**: plausibile ma senza evidenza; da verificare.

---

## 0. Limiti della ricerca (da leggere per primi)

Questa sessione gira in un container con rete limitata da una policy di uscita. Ecco i risultati degli accessi tentati:

| Risorsa | Esito | Dettaglio |
|---|---|---|
| `https://archive.fondazioneilmc.it/` | Bloccato | Il proxy di uscita risponde `HTTP 403` (host non consentito). WebFetch: `getaddrinfo ENOTFOUND`. |
| `https://archivia.donnapaola.it/` | Bloccato | Stesso esito. |
| `www.fondazioneilmc.it`, `www.donnapaola.it` | Bloccati | Stesso esito. |
| `www.medinet.it` (sito del produttore) | Bloccato | `403` dal proxy, `ENOTFOUND` da WebFetch. |
| `web.archive.org` (Wayback Machine) | Non raggiungibile | Connessione resettata in fase TLS (curl 35); WebFetch: "unable to fetch". |
| `crt.sh`, ricerca NuGet (`azuresearch-usnc.nuget.org`) | Bloccati | `403` dal proxy. |
| `api.nuget.org` (flat container) | Raggiungibile | Usato per verificare ID di pacchetto esatti. |
| `registry.npmjs.org` | Raggiungibile | Usato per la ricerca di pacchetti. |
| `github.com` (pagine profilo, via WebFetch) | Raggiungibile | Usato. |
| API GitHub (ricerca codice/repository) | Parziale | La ricerca globale funziona; gli endpoint `users/*` e i filtri `user:` sono negati da questa sessione. |
| Motore di ricerca web | Raggiungibile | Ha restituito estratti di pagine indicizzate. |

Ho proposto un ambiente con accesso a questi soli host; la proposta è stata rifiutata e non l'ho ripresentata.

**Conseguenza:** non ho potuto leggere direttamente l'HTML, le intestazioni HTTP o i bundle JS delle due installazioni. Le Fasi 2–5 restano quindi in larga parte **non verificabili** da qui. Riporto solo ciò che le fonti indirette dimostrano e, per il resto, un piano di verifica preciso (§7).

---

## 0-bis. Aggiornamento: evidenze DNS e WHOIS

Dati raccolti dall'utente con Google Public DNS (`dns.google`) e con il Web Whois del Registro .it, il 01/12/2026, e incollati in sessione.

### DNS
| Nome | Record | Valore | Certezza |
|---|---|---|---|
| `archive.fondazioneilmc.it` | CNAME | `www.medinet.it.` (TTL 900) | [V] |
| `www.medinet.it` | CNAME | `medinet.it.` | [V] |
| `medinet.it` | A | `178.18.246.63` | [V] |
| `archivia.donnapaola.it` | A | `161.97.161.90` (TTL 3600), nessun CNAME | [V] |
| `archivia.donnapaola.it` | SOA (Authority) | `dns.technorail.com. hostmaster.archivia.donnapaola.it. 2026060103 …` | [V] |

### WHOIS (.it)
| Dominio | Registrante | Registrar / NS | Creazione |
|---|---|---|---|
| `fondazioneilmc.it` | Istituto di Letteratura Musicale Concentrazionaria (contatto: e-mail personale) | Register S.p.a. / ns1-2.register.it | 12/09/2016 |
| `lacasadelfuorilegge.it` | Comune di Gravina in Puglia (PEC istituzionale) | Register S.p.a. / ns1-2.register.it | 11/11/2023 |
| `archive.fondazioneilmc.it` | "Dominio Non Assegnabile": è un sottodominio, quindi un record DNS e non un dominio registrato | — | — |

### Conclusioni
- **`archive.fondazioneilmc.it` è servito dallo stesso host del sito di Medinetwork.** Il CNAME punta a `www.medinet.it`, che risolve su `178.18.246.63`, lo stesso IP di `medinet.it`. **[V]** È la prima evidenza tecnica diretta che collega l'archivio ILMC a Medinetwork.
- Sullo stesso server girano verosimilmente sia il sito del produttore sia l'istanza ILMC, con instradamento per nome host (virtual host o reverse proxy). Potrebbe trattarsi di un'installazione multi-cliente. [I]
- **`archivia.donnapaola.it` gira su un server diverso** (`161.97.161.90`, record A diretto, nessun CNAME verso Medinetwork). Il DNS del sottodominio è gestito su `dns.technorail.com`, cioè l'infrastruttura DNS di Aruba/Technorail. **[V]** Per DonnaPaola il legame con Medinetwork resta **non dimostrato**.
- **Hosting: entrambi su VPS Contabo GmbH (Monaco), su due macchine distinte.** [V]

  | IP | PTR | Blocco RIPE (RDAP) |
  |---|---|---|
  | `178.18.246.63` (medinet.it + archive.fondazioneilmc.it) | `vmi1164213.contaboserver.net` | 178.18.240.0/21, `CONTABO`, ASSIGNED PA, DE |
  | `161.97.161.90` (archivia.donnapaola.it) | `vmi2243434.contaboserver.net` | 161.97.160.0/20, `CONTABO` / Contabo GmbH, ASSIGNED PA, DE |

  Lo stesso tipo di hosting è coerente con un unico fornitore, ma resta un indizio debole: Contabo è un provider VPS molto diffuso. [I] Il numero di VM più alto (`vmi2243434` contro `vmi1164213`) fa pensare che la VM di DonnaPaola sia stata creata dopo. [H] Il seriale SOA `2026060103` indica un'ultima modifica della zona DNS di `archivia.donnapaola.it` il 01/06/2026. [I]
- **Certificate Transparency (crt.sh, dati incollati dall'utente):** [V]

  | Host | Certificati | Periodi |
  |---|---|---|
  | `medinet.it` | Thawte EV (DigiCert), multi-SAN | 2023-07 → 2026-09-04 |
  | ↳ SAN storici | `www`, `mail`, `webmail` (2023-07); `clinic`, `kvmed`, **`biblio`** (2023-10 → 2025-08); **`demo`** (dal 2025-09, al posto di `biblio`) | |
  | `kv.medinet.it` | ZeroSSL DV (90 gg) | 2023-06 → 2023-09 |
  | `archive.fondazioneilmc.it` | ZeroSSL DV (90 gg) | 2025-10-17 → 2026-01-15; 2026-05-16 → **2026-08-14** |
  | `archivia.donnapaola.it` | ZeroSSL DV (90 gg) poi Sectigo DV (annuale, anche `www.`) | ZeroSSL 2024-11-28 → 2025-05-28; Sectigo 2025-06-09 → **2026-12-20** |

  Lettura:
  - Medinetwork ha più applicazioni sotto il proprio dominio: `clinic.` (gestionale clinico, coerente con il nome "Medi…"), `kvmed.`/`kv.`, **`biblio.`** (2023–2025) e **`demo.`** (dal 09/2025). `biblio.` è il candidato più probabile per un prodotto biblioteca/archivio, forse un precursore di Archiviat; `demo.` potrebbe essere un'istanza dimostrativa. [I]
  - **Cronologia:** `archivia.donnapaola.it` ha certificati dal 28/11/2024; `archive.fondazioneilmc.it` dal 17/10/2025. DonnaPaola è quindi online da prima. [V]
  - **Stesso strumento di rinnovo:** l'archivio ILMC, `kv.medinet.it` e, all'inizio, l'archivio DonnaPaola usano certificati ZeroSSL di 90 giorni, la CA predefinita di `acme.sh`. È compatibile con lo stesso amministratore e gli stessi script; DonnaPaola è poi passata a Sectigo annuale, il tipo di certificato venduto da Aruba, coerente con il DNS su Technorail/Aruba. Indizio moderato, non prova. [I]
  - **Interruzioni:** per `archive.fondazioneilmc.it` non risultano certificati tra il 15/01/2026 e il 16/05/2026, né dopo il 14/08/2026. Anche il certificato di `medinet.it` è scaduto il 04/09/2026. Al 01/12/2026 l'archivio ILMC probabilmente presenta un certificato scaduto o non valido: [I] è coerente con "non ancora accessibile al pubblico, ci stiamo lavorando" (ILMC, 13/08/2026). Si verifica aprendo il sito nel browser.
- **Wayback Machine, indice CDX di `medinet.it` (dominio e sottodomini, incollato dall'utente):** [V]
  - **1998–2005:** Medinetwork ospitava siti di realtà locali di Gravina e dell'Alta Murgia: scuole (`/infiore/`, `/smpadrepio/` con progetti Comenius/PON), la Fiera di San Giorgio (`/Fiera/`, con gli espositori), aziende (`/hsc/`, `/cosvapi/`), una chat (`/Chat/*.asp`), un servizio di statistiche (`/Stat/Default.asp?dominio=www.reteam.it*www.retealtamurgia.it`, `MedStat.asp`) e `Count.exe`. Lo stack era **Microsoft IIS / ASP classico**.
  - **2013–2018:** la radice di `medinet.it` serviva **MDaemon WorldClient** (webmail su Windows: `/LookOut/…`, `WorldClient.dll`, `Powered-MDaemon_transparent.png`, versioni da 13.0.5 a 18.0.2).
  - **2024:** catture della home di **`biblio.medinet.it/` (23/05/2024)**, **`clinic.medinet.it/` (23/05/2024)** e **`kvmed.medinet.it/` (26/08/2024)**. Sono da analizzare (§7).
  - `demo.medinet.it` oggi risponde **NXDOMAIN**: il record DNS è stato rimosso, anche se il nome compare nel certificato valido fino al 09/2026. [V]
  - **Contenuto delle catture 2024** (versione `id_`, sorgente incollato dall'utente): `biblio.`, `clinic.` e `kvmed.medinet.it/` mostrano tutti e tre la **pagina predefinita di IIS** (`<title>IIS Windows Server</title>`, `iisstart.png` 960×600, link `go.microsoft.com/fwlink/?linkid=66138`). [V] Nel 2024 quei nomi puntavano quindi a un **Windows Server con IIS (8.5 o successivo)**, e sulla radice HTTP (porta 80) non era pubblicata nessuna applicazione. [V] Le applicazioni, se esistevano, erano su un percorso diverso da `/`, su HTTPS con un binding per nome host, oppure non ancora pubblicate. [I] Le catture non contengono nulla sul prodotto.
  - La storia del server su piattaforma Microsoft (IIS/ASP, MDaemon) rende **plausibile** che anche Archiviat sia un'applicazione .NET; [H] da verificare sul sorgente delle catture del 2024.
- La stessa coppia registrar/nameserver (Register.it) per `fondazioneilmc.it` e `lacasadelfuorilegge.it` **non** indica un fornitore comune: è il registrar più diffuso, e ciascun ente ha registrato il dominio a nome proprio. [I] La pista "Casa del Fuorilegge ↔ ILMC" non trova riscontro.

---

## 0-ter. Evidenze dal sorgente HTML delle due pagine di login (decisive)

Sorgente HTML (`view-source:`) delle pagine pubbliche di login delle due installazioni, raccolto dall'utente il 01/12/2026. Le pagine sono state inviate nell'ordine richiesto: **A** = presumibilmente `archivia.donnapaola.it`, **B** = presumibilmente `archive.fondazioneilmc.it`. L'attribuzione va confermata, ma le conclusioni valgono per entrambe.

### Identità del prodotto: **verificata**
- Footer identico in A e B: `Powered by <a href="https://archiviat.com">Archiviat</a> © 2024-2026 <a title="Medinetwork Informatica s.r.l." href="https://www.medinet.it">Medinetwork</a>`. **[V]**
- Nome interno dell'applicazione: **`Archivia`** (`Archivia.styles.css`, `Archivia v1.5.0`). "Archiviat" è il marchio commerciale. **[V]**
- Sito del prodotto: **`https://archiviat.com`**. Non è indicizzato dai motori di ricerca e da qui non è raggiungibile. **[V]** per il link, contenuto sconosciuto.
- **Stessa versione e stessa build** in A e B: `Archivia v1.5.0`, `Build: 20251112T170219`, cioè 12/11/2025 alle 17:02:19. **[V]**

### Stack tecnico: **verificato**
| Componente | Evidenza nel sorgente | Certezza |
|---|---|---|
| **ASP.NET Core, Blazor Web App (.NET 8 o successivo)** | `<script src="_framework/blazor.web.js">` (lo script unificato introdotto con .NET 8) | [V] |
| **Modalità di rendering Interactive Server** (SignalR) | `<!--Blazor:{"type":"server","prerenderId":…}-->`, `<!--Blazor-Server-Component-State:…-->` | [V] |
| **ASP.NET Core Identity** (template "Individual Accounts" di Blazor) | `form method="post" action="/Account/Login?ReturnUrl=%2F"`, campi `Input.Email`, `Input.Password`, `_handler=login`, link `Account/ResendEmailConfirmation` e `Account/ForgotPassword`, testo "Usa un account locale per entrare." (traduzione di "Use a local account to log in." del template Microsoft) | [V] |
| **Antiforgery e Data Protection** | `__RequestVerificationToken` con prefisso `CfDJ8…` | [V] |
| **DevExpress Blazor** (componenti UI commerciali) | `_content/DevExpress.Blazor/modules/dx-*.js`, `DevExpress.Blazor.Themes/bootstrap-external.bs5.min.css`, tag `<dxbl-drawer>`, `<dxbl-form-layout>`, ecc. | [V] |
| Bootstrap 5, Font Awesome (classi `fa-solid`) | `css/bootstrap/bootstrap.css`, `bs5` | [V] |
| CSS isolation di Blazor | attributi `b-xxxxxxxxxx`, `Archivia.styles.css` | [V] |

### Librerie frontend e servizi esterni: **verificati** (caricati dalla pagina)
| Libreria / servizio | URL | Uso probabile |
|---|---|---|
| **Vimeo Player API** | `https://player.vimeo.com/api/player.js` | **riproduzione video ospitati su Vimeo** [I] |
| **Pannellum** | `/js/pannellum.js`, `css/pannellum.css` | visualizzatore di **panorami/foto a 360°** [I] |
| **Leaflet 1.7.1** + **leaflet-omnivore 0.3.4** + **leaflet.fullscreen 1.6.0** | `unpkg.com/…` | **mappe** con dati georeferenziati; omnivore carica KML/GPX/CSV/WKT [I] |
| **QRCode.js** | `/js/qrcode.js` | generazione di QR code, per esempio per schede o oggetti [I] |
| **Google Analytics 4** | `googletagmanager.com/gtag/js?id=G-RPHT7RL3J4` | statistiche; **stesso ID di misurazione in A e B** [V] → proprietà GA probabilmente gestita dal fornitore [I] |
| Google Fonts | EB Garamond, Montserrat | tipografia |
| Script applicativo | `/js/app.js` | **da analizzare**: file statico pubblico, può contenere la logica per audio, video e PDF |

Altri dettagli: `oncontextmenu="return false;"` disabilita il tasto destro (protezione dei contenuti lato client) [V]. Il codice GA legge `document.title` diviso da `|` in `page_title`, `content_group` e `content_type` [V].

### Percorsi osservati (dal sorgente, non ipotizzati)
| URL relativo | Metodo | Parametri | Note | Certezza |
|---|---|---|---|---|
| `/` | GET | — | porta al login (`ReturnUrl=%2F`): **tutto il sito richiede autenticazione** | [V] per il form, [I] per il redirect |
| `/Account/Login?ReturnUrl=%2F` | POST | `Input.Email`, `Input.Password`, `__RequestVerificationToken`, `_handler=login` | form HTML di ASP.NET Core Identity, autenticazione via cookie [I] | [V] |
| `/Account/ResendEmailConfirmation` | GET (link) | — | pagina Identity | [V] |
| `/Account/ForgotPassword` | GET (link) | — | pagina Identity | [V] |
| `/static-content?title=Terms&content=terms` | GET (link) | `title`, `content` | termini d'uso | [V] |
| `/static-content?title=Privacy&content=privacy` | GET (link) | `title`, `content` | privacy | [V] |
| `/_framework/blazor.web.js`, `/js/app.js`, `/js/qrcode.js`, `/js/pannellum.js`, `/images/logo.png` | GET | — | risorse statiche | [V] |

Nella pagina **non c'è nessun link di registrazione** (`/Account/Register`): gli account sono creati dall'amministratore. [V] per l'assenza del link; l'esistenza della route non è verificata, né va verificata.

### Differenze tra A e B
- Hash diversi per `css/bootstrap/bootstrap.css`, `css/site.css` e `Archivia.styles.css`, nonostante versione e build identiche: **personalizzazione grafica per cliente** (tema e branding). [V] per gli hash, [I] per il motivo.
- Prefissi diversi dei token Data Protection (`CfDJ8CR8tJKF…` contro `CfDJ8KW4YVe3…`): **chiavi crittografiche distinte**, quindi due istanze separate. È coerente con i due IP diversi (§0-bis). [V] token, [I] interpretazione.
- Tutto il resto (librerie, versioni CDN, componenti DevExpress, GA ID, struttura) è identico. [V]

---

## 0-quater. Analisi di `/js/app.js` (file statico pubblico) e intestazioni HTTP

Letto il 02/12/2026 da `archivia.donnapaola.it` e `archive.fondazioneilmc.it`. Il file è **pubblico** (nessuna autenticazione per i file statici). Non ho inviato richieste ad alcun endpoint applicativo: quanto segue viene dalla lettura del solo sorgente JS e dalle intestazioni delle risposte.

### Intestazioni HTTP (verificato)
- Entrambi gli host: `Server: Microsoft-IIS/10.0`, `Strict-Transport-Security: max-age=2592000`. `archive.fondazioneilmc.it` espone anche `X-Powered-By: ASP.NET`. **[V]** Conferma Windows Server + IIS 10 + ASP.NET, coerente con §0-ter.
- `GET /` risponde **302 → `/Account/Login?ReturnUrl=%2F`**: l'intera app è dietro autenticazione. **[V]**
- `/js/app.js` è **identico** (stesso SHA-256) sui due host, `Last-Modified: 10/11/2025`. **[V]** Stesso prodotto, stessa build (coerente con §0-ter).

### `app.js`: funzioni e cosa rivelano (verificato dal sorgente)
- **Player audio nativo** (`AudioPLayerInit`): usa un elemento HTML5 `<audio>` con UI personalizzata (play/pausa, volume, barra di avanzamento). L'audio è quindi riprodotto **nativamente dal browser**, non via servizio esterno. [V] funzione; [I] uso.
- **Pannellum** (`pannellumViewer`): panorami 360° equirettangolari. [V]
- **Visore immagini a schermo intero** (`openFullscreen`): API Fullscreen native su un `<img>`. [V]
- **QR code per 2FA** (`create2FAQRCode`, parametro `uri`): l'app supporta l'**autenticazione a due fattori TOTP** (app authenticator). [V] → dettaglio utile: gli account possono avere 2FA.
- **Mappe Leaflet + OpenStreetMap** (`openMap`): carica segnaposti da file **KML**. Centro mappa `[40.7774, 16.7651]` e "companyCenter" `[40.9432, 16.7606]`, coordinate dell'area **Altamura/Gravina (Murgia)**. [V]
- **Interop C#** via `csharpContext.invokeMethodAsync('SaveNewHeight', …)`: conferma **Blazor Server** (chiamate .NET da JS sul circuito SignalR). [V]
- **Editor di testo ricco** (`.ql-editor` = Quill, usato internamente da DevExpress HtmlEditor): c'è un back-office di redazione delle schede. [I]

### Endpoint referenziato nel frontend pubblico (verificato come riferimento, NON testato)
- Nel codice della mappa: `omnivore.kml('/api/image/download?path=maps/' + kmlFile + '.kml')`.
  - **Endpoint:** `GET /api/image/download`
  - **Parametro:** `path` (qui valorizzato come `maps/<nome>.kml`)
  - **Fonte:** stringa letterale in `/js/app.js` (file pubblico). **[V] che è referenziato**; comportamento, risposta e controlli di accesso **non verificati di proposito**.
  - È il percorso con cui l'app recupera i file (KML e, dal nome, probabilmente immagini e altri media): i contenuti sono serviti **dalla stessa applicazione** dietro il cookie di sessione, non da una CDN esterna (eccetto i video, su Vimeo). [I]
- **Nota deontologica.** Un endpoint di download parametrico su `path` è esattamente il tipo di superficie che **non** va sondato senza autorizzazione del titolare: niente richieste con `path` arbitrari, niente prove di path traversal, niente tentativi di scaricare contenuti. Lo registro come dato di architettura e mi fermo qui. Una verifica del comportamento va chiesta a Medinetwork o fatta dal titolare (ILMC/DonnaPaola) su autorizzazione.

---

## 1. Swagger/OpenAPI: risultato

> **Aggiornamento dopo §0-ter: perché quasi certamente non esiste una documentazione Swagger.**
> Archiviat è una **Blazor Web App in modalità Interactive Server**. In questa architettura l'interfaccia **non chiama API REST**: i componenti girano sul server e il browser riceve gli aggiornamenti del DOM su una **connessione SignalR persistente** (WebSocket, endpoint predefinito `/_blazor`). Il login è un **form HTML POST** di ASP.NET Core Identity. Il frontend non contiene quindi nessuna chiamata `fetch`/XHR verso `/api/…` da documentare, e un'applicazione così di norma non include Swashbuckle, NSwag o `Microsoft.AspNetCore.OpenApi`. [I forte: deriva dall'architettura verificata]
> Restano due possibilità da non escludere:
> 1. Endpoint HTTP dedicati ai **file multimediali** (download o streaming di audio, PDF e immagini), perché Blazor Server non trasferisce bene i binari su SignalR. Se esistono, si vedono in `/js/app.js` o nel traffico di rete di una sessione autenticata, e restano coperti dal cookie di autenticazione. [H]
> 2. Un'eventuale API separata per integrazioni, di cui non c'è alcun indizio. [H]
>
> **Conclusione operativa:** cercare un percorso `/swagger` non ha basi. La documentazione delle interfacce, se esiste, è interna a Medinetwork.

**Esito: nessuna documentazione Swagger/OpenAPI di Archiviat individuata in fonti pubbliche. [V]**

Fonti verificate, tutte con esito negativo:

| Fonte | Ricerca | Risultato |
|---|---|---|
| Motore di ricerca | `"Archiviat"`, `"Archiviat" Medinetwork`, `"Archiviat" software archivio`, `site:archive.fondazioneilmc.it`, `site:archivia.donnapaola.it`, `"Archiviat" login …` | Nessuna pagina del prodotto, delle due installazioni o di file `swagger.json`/`openapi.*` indicizzati. |
| Ricerca codice GitHub | `"donnapaola.it"`, `archivia.donnapaola`, `Archiviat Medinetwork` | 0 risultati. |
| Ricerca codice GitHub | `fondazioneilmc` | 2 risultati, entrambi in `cirosantilli/expired-domain-names-by-day-2020` (liste di domini scaduti, non pertinenti). |
| Ricerca codice GitHub | `archiviat swagger` | Solo falsi positivi ("archiviato" in file di localizzazione italiani; SDK Swagger di ARXivar, prodotto diverso). |
| NuGet (ID esatti) | `archiviat`, `medinetwork`, `medinetwork.archiviat`, `archiviat.core`, `archiviat.api`, `archivia` | Tutti `404`: nessun pacchetto pubblico con questi ID. |
| npm | `archiviat`, `medinetwork` | 0 pacchetti. |

**Perché non è disponibile, per quanto si può dire:**
- Non esiste una specifica OpenAPI pubblicata o indicizzata da motori di ricerca o GitHub. [V]
- Non esiste un SDK/pacchetto pubblico che ne derivi (NuGet/npm). [V]
- Se Swagger UI è esposto sulle istanze, non è linkato da pagine indicizzate e non ho potuto verificarlo direttamente. [V per il limite; nessuna conclusione sull'esistenza]
- Per prodotti gestionali verticali di piccole software house è frequente che la UI di Swagger sia attiva solo in ambiente di sviluppo (per esempio `app.UseSwagger()` dentro `if (env.IsDevelopment())`) oppure non sia proprio presente. [H, nessuna evidenza specifica per Archiviat]

**Non ho dedotto né indicato percorsi "standard"** (`/swagger`, `/swagger/v1/swagger.json`, `/openapi/v1.json`, `/scalar`, ecc.) come esistenti: non ce n'è evidenza.

---

## 2. Produttore e prodotto

### 2.1 Medinetwork

| Fatto | Certezza | Fonte |
|---|---|---|
| Esiste **MediNetwork Informatica S.r.l.**, Gravina in Puglia (BA), P.IVA 05061480728, e-mail `info@medinet.it`. | [V] | [medinet.it](http://www.medinet.it/) (estratto indicizzato); [amministrazionicomunali.it](https://www.amministrazionicomunali.it/puglia/gravina-in-puglia/medinetwork-informatica-societa-a-responsabilita-limitata) |
| Sito ufficiale: `www.medinet.it`, che nell'estratto indicizzato risulta "in costruzione". | [V] (estratto); non letto direttamente | Risultato di ricerca "MediNetwork Informatica S.r.l. - Home Page" |
| Fondata nel 1997; attività: produzione di software (programmazione informatica). | [V] | [Creditsafe](https://www.creditsafe.com/business-index/it-it/company/medinetwork-informatica-societa-a-responsabilita-limitata-it01838454) |
| Iscritta al MePA, con un lotto "licenze software" aggiudicato il 20/03/2023. Due indirizzi diversi nelle fonti: C.so Vittorio Emanuele 14 oppure Via Roma 7. | [V] | amministrazionicomunali.it |
| Account GitHub `medinetwork`: esiste, 0 repository pubblici, nessun profilo compilato. | [V] | https://github.com/medinetwork |
| Account GitHub `Archiviatech`: esiste, 0 repository pubblici, nessun profilo compilato. Nessun legame dimostrabile con Medinetwork. | [V] esistenza; legame [H] | https://github.com/Archiviatech |
| Nessun repository GitHub/GitLab pubblico, pacchetto NuGet, manuale tecnico, demo pubblica o specifica OpenAPI trovati. | [V] (negativo, entro le fonti consultate) | §1 |

**Omonimi da non confondere** [V]:
- *Medis Italia* (Ferentino), con il suo prodotto "MediNet" per centri diagnostici ([medisitalia.it](https://www.medisitalia.it/)).
- *Medinet Srl* (Milano, dispositivi medici).
- *Medinet* australiana, Medinet BC (Canada), Medinet Schema (Svezia).
- I repository GitHub `rakin134430/medinetwork` e `yasuoh442-create/medinetwork` (progetti didattici e cliniche, non pertinenti).

### 2.2 "Archiviat" e "Archivia": distinzione dei nomi

| Nome | Cos'è | Certezza | Fonte |
|---|---|---|---|
| **Archiviat** | Nome del prodotto indicato nella richiesta. Non ho trovato alcuna fonte pubblica che lo citi. | [V] (assenza di fonti) | §1 |
| **Archivia (DonnaPaola)** | Sezione/progetto della *DonnaPaola Arts Farm* (Altamura, BA), a cura di Laura Marchetti: "sistema digitale di catalogazione e consultazione" della cultura contadina della Murgia, con quattro macro-sezioni: antropologia visiva, narrativa e tradizioni orali, fotografica, **sonora**. Finanziato con l'avviso "Radici e Ali" (POR Puglia 2014–2020). | [V] | [artsfarm.donnapaola.it](https://artsfarm.donnapaola.it/), [Chi siamo – Arts Farm](https://artsfarm.donnapaola.it/chi-siamo/), [Artribune](https://www.artribune.com/arti-visive/arte-contemporanea/2022/05/donnapaola-arts-farm-puglia/), [segnonline](https://segnonline.it/donnapaola-arts-farm/), [BariToday](https://www.baritoday.it/social/arts-farm-donnapaola-polo-culturale-nel-cuore-della-murgia.html) |
| *Archivia* (Roma) | Biblioteca/archivio femminista della Casa Internazionale delle Donne. **Non correlato.** | [V] | [Aspectus, Sinagra 2025](https://aspectus.york.ac.uk/Issues/issue-vii-2025/article-elena-sinagra) |
| *ARCHIVIA Medicals* (Brasile) | Certificazione di cartelle cliniche. **Non correlato.** | [V] | [archivia.com.br](https://www.archivia.com.br/) |
| *ARXivar* (Able Tech) | Gestione documentale con SDK Swagger pubblico su GitHub (`Arxivar/Arxivar-Framework`). **Prodotto diverso**; da non confondere nei risultati di ricerca. | [V] | GitHub |

Inferenze sul legame produttore ↔ installazioni:
- `archivia.donnapaola.it` è con ogni probabilità il front-end di consultazione del progetto "Archivia" della DonnaPaola Arts Farm. [I] Il nome del sottodominio coincide con quello del progetto.
- Il fatto che Medinetwork sia il fornitore è **geograficamente plausibile** [I]: Medinetwork ha sede a Gravina in Puglia, DonnaPaola è ad Altamura (comune confinante) e la Fondazione ILMC è a Barletta (stessa area). **Nessuna fonte pubblica trovata lo conferma** per nessuna delle due installazioni. [V per l'assenza]

---

## 3. Endpoint individuati

**Nessun endpoint verificato.** [V]

| URL | Metodo | Parametri | Risposta | Autenticazione | Fonte | Certezza |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

Motivo: per individuare endpoint referenziati dal frontend servono l'HTML e i bundle JS/CSS delle istanze, oppure copie storiche (Wayback). Nessuna di queste risorse era raggiungibile (§0). Nessun estratto indicizzato contiene URL di API.

---

## 4. Architettura tecnica

### Componenti confermati
| Componente | Certezza | Fonte |
|---|---|---|
| Esistenza dei due hostname (nominati nella richiesta). Raggiungibilità pubblica e risoluzione DNS **non** verificabili da qui. | [V] parziale | — |
| Il sito istituzionale `www.fondazioneilmc.it` è distinto da `archive.fondazioneilmc.it` e ha URL del tipo `/post/<slug>`, `/en/…`, con titoli "top of page". | [V] (URL e titoli nei risultati di ricerca) | Risultati di ricerca |
| `artsfarm.donnapaola.it` e `www.donnapaola.it` sono siti distinti da `archivia.donnapaola.it`. | [V] | Risultati di ricerca |

### Inferenze
- Il sito istituzionale ILMC ha un pattern di URL (`/post/…`, "top of page") tipico di un costruttore di siti hosted (es. Wix). È quindi un sistema separato dall'archivio sul sottodominio `archive.`. [I]
- Il sito DonnaPaola e Arts Farm usa URL in stile WordPress (`/chi-siamo/`, slug lunghi). Anche qui l'archivio sul sottodominio è verosimilmente un'applicazione separata. [I]

### Sconosciuti
Stack server (ASP.NET Core o altro), versione, framework frontend (MVC/Razor, Blazor, SPA), libreria OpenAPI (Swashbuckle, NSwag, `Microsoft.AspNetCore.OpenApi`, Scalar), schema di autenticazione (cookie/Identity, JWT), hosting e CDN, storage dei media.

Nessuna evidenza a favore di .NET. Le librerie nominate nella richiesta sono un'**ipotesi** da verificare (§7). [H]

---

## 5. Gestione multimediale

> **Aggiornamento dopo §0-ter** [V = libreria caricata dalla pagina; I = uso dedotto]
> - **Video:** è caricata la Vimeo Player API → video ospitati su **Vimeo** e incorporati con il player ufficiale (streaming gestito da Vimeo). [V] libreria, [I] uso.
> - **Foto 360°:** Pannellum → panorami equirettangolari. [V]/[I]
> - **Mappe:** Leaflet + omnivore → oggetti georeferenziati, probabilmente con layer KML/GPX/CSV. [V]/[I]
> - **Audio, PDF e immagini:** nessuna libreria specifica nella pagina di login (niente pdf.js, niente player audio dedicato). Verosimilmente si usano `<audio>`, `<img>` o `<iframe>`/`<embed>` nativi, serviti dal server dell'applicazione dopo l'autenticazione. [H] Da verificare in `/js/app.js`.
>
> **Aggiornamento dopo §0-quater (da `app.js`):**
> - **Audio:** elemento HTML5 `<audio>` con player personalizzato (`AudioPLayerInit`). Riproduzione **nativa nel browser**, file servito dall'app. [V] funzione, [I] sorgente del file.
> - **Immagini:** `<img>` con API Fullscreen native (`openFullscreen`). [V]
> - **Mappe:** Leaflet + OpenStreetMap, segnaposti da file **KML** recuperati via `GET /api/image/download?path=maps/<nome>.kml`. [V]
> - **Recupero file:** l'app usa un endpoint interno `/api/image/download?path=…` (stessa origine, dietro autenticazione) per i file; i **video** sono invece su **Vimeo**. [V] riferimento in `app.js`; comportamento non testato (vedi nota deontologica §0-quater).
> - **PDF:** nessun visualizzatore PDF dedicato trovato nel JS pubblico. Resta da determinare. [H]

| Aspetto | Stato | Note e fonte |
|---|---|---|
| Contenuti audio previsti | [V] lato contenuti | DonnaPaola/Archivia ha una "sezione sonora" (fonti Arts Farm). ILMC conserva registrazioni audio e video (27 CD, centinaia di ore di interviste), da [fondazioneilmc.it/en/archivio](https://www.fondazioneilmc.it/en/archivio). |
| Accesso ai media ILMC | [V] parziale | La Bibliomediateca indica "consultazione su prenotazione" in sala e postazioni digitali ([fondazioneilmc.it/bibliomediateca](https://www.fondazioneilmc.it/bibliomediateca)). Per la Collezione Pacifici, digitalizzata da Studio Sorriso (Bari) con backup su hard disk, l'accesso dal sito web è "previsto", non confermato ([barlettalive.it, 31/07/2026](https://barlettalive.it/2026/07/31/la-fondazione-ilmc-di-barletta-conclude-la-digitalizzazione-della-collezione-emanuele-pacifici/)). |
| Accesso ai media DonnaPaola | [V] come intenzione dichiarata | I materiali sarebbero stati "resi consultabili nella torre tecnologica", la sede informatica dell'Archivio dei saperi dell'Alta Murgia (fonti Arts Farm 2022–2024). Ciò suggerisce una consultazione anche in loco, non necessariamente pubblica online. [I] |
| Endpoint HTTP dedicati, streaming o download, Range/206, HLS/DASH | **Sconosciuto** | Nessuna evidenza. |
| PDF e immagini (visualizzatore, IIIF, pdf.js, ecc.) | **Sconosciuto** | Nessuna evidenza. |
| Servizi esterni (CDN, storage cloud, YouTube/Vimeo, SoundCloud) | **Sconosciuto** | Nessuna evidenza. |

---

## 6. Confronto tra le installazioni

| Criterio | `archive.fondazioneilmc.it` | `archivia.donnapaola.it` | Evidenza |
|---|---|---|---|
| Stesso prodotto | **Ospitato da Medinetwork** (CNAME → `www.medinet.it`, IP `178.18.246.63`) [V] | Server distinto (`161.97.161.90`), nessun legame DNS con Medinetwork [V] | §0-bis. Stesso prodotto: non dimostrato. |
| Stesso server | — | — | **No**: IP diversi [V] |
| Stessa versione | Non verificabile | Non verificabile | — |
| Stesse librerie | Non verificabile | Non verificabile | — |
| Stessa struttura applicativa | Non verificabile | Non verificabile | — |
| Differenze nella pubblicazione delle API | Non verificabile | Non verificabile | — |
| Contesto | Fondazione ILMC, Barletta: musica concentrazionaria 1933–1953. Partiture, documenti, audio e video. | DonnaPaola Arts Farm, Altamura: cultura rurale della Murgia. Sezioni visiva, orale, foto e sonora. | [V] |
| Vicinanza geografica al produttore | ~60 km da Gravina | Confinante con Gravina | [V] località; legame commerciale [H] |

Unico punto in comune dimostrabile: entrambe sono istituzioni culturali dell'area di Bari/BAT con archivi multimediali che includono audio, e il nome del sottodominio richiama un archivio. [V] Il resto è [H].

---

## 7. Prossimi passi (verifiche mirate, non invasive)

Tutte le verifiche seguenti sono **letture passive** di risorse che il sito serve a qualunque visitatore. Si possono fare da un normale browser oppure da questa sessione, se nell'ambiente vengono consentiti gli host `archive.fondazioneilmc.it`, `archivia.donnapaola.it`, `web.archive.org` (e facoltativamente `www.medinet.it`, `crt.sh`).

**A. Identificazione dello stack (1 richiesta per host)**
1. `GET /` e lettura delle intestazioni: `Server`, `X-Powered-By`, `X-AspNet-Version`, `X-AspNetMvc-Version`, `Set-Cookie` (nomi come `.AspNetCore.Antiforgery.*`, `.AspNetCore.Identity.Application`, `ASP.NET_SessionId`, `ARRAffinity` indicano rispettivamente ASP.NET Core, Identity, ASP.NET classico e Azure App Service).
2. Sorgente HTML: `<meta name="generator">`, `__RequestVerificationToken`, `_framework/blazor.*.js`, `asp-append-version` (`?v=` su CSS/JS), footer con nome e versione del prodotto o credito "Medinetwork".
3. `robots.txt`, `sitemap.xml`, `/.well-known/security.txt`: file pubblici per definizione, talvolta elencano percorsi API o di documentazione.

**B. Ricerca della documentazione Swagger senza indovinare percorsi**
4. Nei bundle JS caricati dalla home, cercare le stringhe `swagger`, `openapi`, `/api/`, `baseUrl`, `apiUrl`, `fetch(`, `axios`, `$.ajax`, `hubs/` (SignalR). Un percorso trovato qui è un **endpoint referenziato** con fonte verificabile.
5. Aprire DevTools → Network durante la navigazione pubblica (ricerca, apertura di una scheda, riproduzione audio) e registrare URL, metodo, parametri, `Content-Type` e codice di ogni chiamata XHR/fetch. È la fonte più affidabile per §3.
6. Solo se uno dei passi 2–5 cita un percorso di documentazione, richiederlo **una sola volta**. Un `302` verso il login **non** conferma che il percorso esista.

**C. Multimedia**
7. Durante la riproduzione di un audio pubblico, controllare in Network: URL del media (stesso host o CDN esterno), `Content-Type`, `Accept-Ranges: bytes` e risposte `206 Partial Content` (stream progressivo) oppure manifest `.m3u8`/`.mpd` (HLS/DASH). Controllare anche `Content-Disposition` (download vs inline).
8. Per PDF e immagini: verificare se si usano pdf.js, un visualizzatore IIIF (`info.json`, Mirador, OpenSeadragon) o semplici `<img>`/`<embed>`.

**D. Fonti storiche e di contesto**
9. Wayback Machine, lista delle catture: `https://web.archive.org/cdx/search/cdx?url=<host>/*&fl=timestamp,original,mimetype,statuscode&collapse=urlkey`. Può rivelare JS, percorsi e versioni passate senza toccare il server.
10. Certificate Transparency (`crt.sh/?q=%.fondazioneilmc.it` e `%.donnapaola.it`): altri sottodomini (es. `api.`, `media.`, `admin.`) e la data di attivazione.
11. Record DNS (A/CNAME) dei due host: stesso IP o stesso provider indicherebbe la stessa infrastruttura del fornitore.

**E. Canale diretto (il più rapido per ottenere la spec)**
12. Chiedere a Medinetwork (`info@medinet.it`) la specifica OpenAPI o la documentazione API di Archiviat. Se si opera per conto di una delle due istituzioni, chiederla tramite l'ente cliente.
13. Chiedere a Fondazione ILMC (`bibliomediateca@fondazioneilmc.it`) e a DonnaPaola (`info@donnapaola.it`) chi sia il fornitore della piattaforma e se esista un'API pubblica o un export (OAI-PMH, CSV, JSON).

---

## 8. Fonti consultate

- MediNetwork Informatica S.r.l., Home Page (estratto indicizzato): http://www.medinet.it/
- amministrazionicomunali.it, scheda Medinetwork: https://www.amministrazionicomunali.it/puglia/gravina-in-puglia/medinetwork-informatica-societa-a-responsabilita-limitata
- Creditsafe, scheda Medinetwork: https://www.creditsafe.com/business-index/it-it/company/medinetwork-informatica-societa-a-responsabilita-limitata-it01838454
- GitHub: https://github.com/medinetwork, https://github.com/Archiviatech
- Fondazione ILMC: https://www.fondazioneilmc.it/en/archivio, https://www.fondazioneilmc.it/archivio, https://www.fondazioneilmc.it/bibliomediateca
- Collezione Pacifici: https://barlettalive.it/2026/07/31/la-fondazione-ilmc-di-barletta-conclude-la-digitalizzazione-della-collezione-emanuele-pacifici/, https://www.fondazioneilmc.it/post/la-fondazione-ilmc-di-barletta-ha-concluso-la-digitalizzazione-della-collezione-emanuele-pacifici-t
- DonnaPaola: https://www.donnapaola.it/en/, https://www.donnapaola.it/chi-siamo/
- DonnaPaola Arts Farm / Archivia: https://artsfarm.donnapaola.it/, https://artsfarm.donnapaola.it/chi-siamo/, https://www.artribune.com/arti-visive/arte-contemporanea/2022/05/donnapaola-arts-farm-puglia/, https://segnonline.it/donnapaola-arts-farm/, https://www.baritoday.it/social/arts-farm-donnapaola-polo-culturale-nel-cuore-della-murgia.html
- Omonimi: https://www.medisitalia.it/, https://www.archivia.com.br/, https://aspectus.york.ac.uk/Issues/issue-vii-2025/article-elena-sinagra

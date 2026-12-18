# gov-a11y — Guida alla configurazione (targets JSON)

Il file di config (`--config`) descrive **cosa** scansionare e **come**. È un JSON con:

- chiavi che iniziano con `$` → **ignorate** (commenti/metadati, es. `$app`, `$comment`);
- un blocco opzionale **`defaults`** → parametri validi per tutti i target;
- una o più chiavi di **target** (ogni chiave di primo livello non-`$` e diversa da `defaults`).

Precedenza dei parametri: **CLI > target > defaults > built-in**. Le funzionalità booleane accese in
config (`lighthouse`, `screenReader`, `crawl`) si possono **disabilitare da CLI** con i flag
`--no-lighthouse`, `--no-screen-reader`, `--no-crawl` (vedi `GUIDA-esecuzione.md`).

```jsonc
{
  "$app": "Etichetta app (mostrata nei titoli dei report)",
  "defaults": { ... },        // parametri globali (vedi sotto)
  "console":  { ... },        // un target
  "monitor":  { ... }         // un altro target
}
```

## Blocco `defaults` (e override per-target)

Queste chiavi si possono mettere in `defaults` (globali) **oppure** dentro un singolo target (override).
Tutte hanno un default built-in, quindi sono opzionali.

| Chiave | Tipo | Default | Descrizione |
|---|---|---|---|
| `tags` | stringa csv | `wcag2a,wcag2aa,wcag21a,wcag21aa,wcag22aa,best-practice` | Tag axe da applicare: WCAG fino al livello AA delle 2.2, più le regole di buona pratica. I tag AAA sono esclusi di proposito |
| `crawl` | intero | `0` | Pagine da scoprire/scansionare dopo il login (0 = solo `pages[]`) |
| `crawlDepth` | intero | `2` | Profondità BFS del crawl |
| `screenReader` | booleano | `false` | Esegue il virtual screen reader su ogni vista |
| `lighthouse` | booleano | `false` | Calcola il punteggio Lighthouse (lento) |
| `equalAccess` | booleano | `false` | **Secondo motore**: IBM Equal Access (modulo opzionale `accessibility-checker-engine`, regole `WCAG_2_2`, livelli A e AA) sullo stesso stato di ogni vista analizzato da axe. Violazioni (`FAIL`) e casi da verificare (`POTENTIAL`) in una sezione propria per vista, in `summary.json` (`equalAccess`, `confrontoMotori`) e in un confronto per criterio WCAG fra i due motori. Nessun gate (equiv. CLI `--equal-access` / `--no-equal-access`) |
| `screenshots` | booleano | `true` | Screenshot di ogni occorrenza (violazioni, casi da verificare, esiti del secondo motore): la zona della vista intorno all'elemento, evidenziato con un bordo rosso, in `screenshot/` e nel report. Lo stesso elemento segnalato da più regole ha un'immagine sola; restano senza immagine gli elementi in iframe o shadow DOM e quelli non visibili (equiv. CLI `--no-screenshots`) |
| `screenshotsMax` | intero | `20` | Quante immagini al massimo per vista |
| `contrastEstimate` | booleano | `true` | Stima del contrasto sui testi da verificare (`color-contrast` di axe) e su quelli segnalati dal secondo motore (`text_contrast_sufficient`): il testo si rende trasparente per un attimo, si fotografa l'area delle sue righe e si confronta il suo colore con ogni pixel di sfondo. Rapporto minimo e massimo, soglia (4,5:1 o 3:1 per il testo grande) ed esito accanto all'occorrenza, tabella per componente nel report, `stimaContrasti` in `summary.json`. Non sposta nulla fra violazioni e casi da verificare e non tocca il gate (equiv. CLI `--no-contrast-estimate`) |
| `contrastEstimateMax` | intero | `40` | Quanti testi al massimo si misurano per vista |
| `contrastEstimateConfirms` | booleano | `false` | I casi da verificare di contrasto (axe `color-contrast`, IBM `text_contrast_sufficient`) che la stima misura sopra soglia su tutto lo sfondo escono dai "da verificare" e passano fra i confermati dalla stima, con la misura, nel report della vista; `contrastConfirmedTotal` in `summary.json`. Gli esiti in parte, sotto soglia e non stimabili restano; violazioni e gate non cambiano (equiv. CLI `--contrast-estimate-confirms`, `--no-contrast-estimate-confirms`) |
| `mouseOnly` | booleano | `true` | Cerca i comandi con un gestore del clic **non raggiungibili da tastiera** |
| `mouseOnlyIgnore` | selettore CSS | — | Esclusioni dal controllo precedente, dichiarate dall'applicazione (es. contenitori con gestione delegata che non sono comandi) |
| `mouseOnlyMax` | intero | `40` | Quanti elementi elencare per vista nel report (il conteggio resta completo) |
| `reflow` | booleano | `false` | **1.4.10**: porta la vista a 320px di larghezza e segnala lo scorrimento orizzontale, con gli elementi che sbordano (equiv. CLI `--reflow` / `--no-reflow`) |
| `textSpacing` | booleano | `false` | **1.4.12**: applica interlinea 1.5, spaziatura lettere 0.12em, parole 0.16em, paragrafi 2em e segnala il testo che viene tagliato per effetto della spaziatura (`overflow: hidden`, ellissi); il testo già troncato con la spaziatura normale è un caso da verificare, quello nascosto di proposito si ignora (equiv. CLI `--text-spacing`) |
| `keyboardWalk` | booleano | `false` | **2.4.7 / 2.4.11 / 2.1.2**: percorre la vista col tasto Tab dall'inizio (fino a `keyboardWalkMax` fermate) e segnala focus senza indicatore visibile (né outline o box-shadow, né un cambio d'aspetto dell'elemento o dei due contenitori più vicini: bordo, fondo, colore, sottolineatura), focus nascosto del tutto da un altro elemento visibile (non conta uno strato trasparente, né chi copre solo una parte), focus bloccato (non contano le parti interne dei campi nativi di data e ora, che Chromium percorre col Tab restando sullo stesso input). Con una finestra modale aperta (`aria-modal="true"` o `<dialog>` modale) il percorso parte dalla finestra; se la finestra ha un solo comando il focus che resta lì non è una trappola. Registra l'ordine di focus in `tabOrder` (evidenza per il 2.4.3). Un passo `scan` con `"keyboard": false` lo salta per quella vista (equiv. CLI `--keyboard-walk`) |
| `keyboardWalkMax` | intero | `45` | Fermate massime del percorso col Tab per vista (equiv. CLI `--keyboard-walk-max`). Il percorso finisce prima se torna a un elemento già visitato o esce dalla pagina; oltre il limite gli elementi non vengono verificati, e nelle viste con molti comandi ripetuti (righe di tabella, icone di una griglia) di solito sono altre copie degli stessi componenti |
| `keyboardWalkWaitMs` | intero | `120` | Attesa in millisecondi dopo ogni Tab, prima di leggere l'elemento col fuoco e il suo aspetto (equiv. CLI `--keyboard-walk-wait-ms`). Serve agli stili del fuoco per applicarsi (transizioni CSS, script sull'evento `focus`): troppo breve, un indicatore che c'è può risultare invisibile. È il costo principale del controllo (fermate × attesa): abbassarlo solo dopo aver verificato che l'esito resti lo stesso sulle viste del target |
| `keyboardWalkWidgetFocus` | booleano | `false` | Con `keyboardWalk`, criteri estesi per il fuoco visibile (2.4.7). Di base si confrontano l'elemento col fuoco e i due contenitori più vicini; acceso si guardano anche: i contenitori più in alto fino al componente che marca il proprio fuoco con una classe che contiene «focus» (le combobox ng-select: l'input è tre livelli sotto il contenitore che cambia bordo, e il componente aggiunge `ng-select-focused`); per un comando trasparente steso sopra un altro elemento (l'input file invisibile sopra il pulsante «carica») gli elementi del suo contenitore; per un comando piccolo (al più 20 elementi interni) l'icona che contiene. Senza la classe del fuoco un contenitore alto non basta: un form evidenziato con `:focus-within` non fa passare i suoi campi. Spento di default perché cambia l'esito sui target già in scansione (equiv. CLI `--keyboard-walk-widget-focus` / `--no-keyboard-walk-widget-focus`) |
| `keyboardWalkObscuredPaintOnly` | booleano | `false` | Con `keyboardWalk`, criterio esteso per il fuoco coperto (2.4.11): copre solo un elemento che in quel punto disegna qualcosa (sfondo, bordo, ombra, testo, immagine o controllo), cercato fra tutti quelli sopra l'elemento col fuoco. Un contenitore fisso vuoto e senza sfondo, come la fascia dei messaggi a comparsa quando non ce ne sono, non copre. Di base conta il primo elemento sopra l'elemento col fuoco, se non è trasparente. Spento di default (equiv. CLI `--keyboard-walk-obscured-paint-only` / `--no-keyboard-walk-obscured-paint-only`) |
| `keyboardWalkIgnoreFocusGuards` | booleano | `false` | Con `keyboardWalk`, per la trappola da tastiera (2.1.2): le sentinelle delle trappole di focus (`.cdk-focus-trap-anchor`, `[data-focus-guard]`, `[data-focus-trap-sentinel]`), elementi invisibili che rimandano il fuoco al primo o all'ultimo comando, non contano come comandi della finestra modale. Senza, un dialog col solo pulsante di chiusura e le sentinelle di Angular CDK risulta una trappola. Spento di default (equiv. CLI `--keyboard-walk-ignore-focus-guards` / `--no-…`) |
| `pointerAside` | booleano | `false` | Prima di ogni vista il puntatore va in un margine della finestra senza comandi sotto, e si attende che i tooltip si chiudano. Senza, il puntatore resta dove l'ha lasciato l'ultimo clic del flow e un tooltip aperto al passaggio del mouse (spesso agganciato al `body`, fuori dai landmark) entra nella vista analizzata. Spento di default (equiv. CLI `--pointer-aside` / `--no-pointer-aside`) |
| `equalAccessIgnoreInert` | booleano | `false` | Con `equalAccess`: scarta gli esiti di IBM sugli elementi inerti (dentro un `[inert]`, es. lo sfondo di una finestra modale), che non ricevono il fuoco e sono fuori dall'albero di accessibilità; axe già non li valuta. Spento di default (equiv. CLI `--equal-access-ignore-inert` / `--no-…`) |
| `lighthouseRetry` | booleano | `false` | Con `lighthouse`: se l'audit fallisce per un errore del momento (`NO_FCP`, `PAGE_HUNG`, `PROTOCOL_TIMEOUT`) lo ripete una volta dopo 5 s. La vista riuscita al secondo tentativo lo dice (`lhNota` in `summary.json`, nota JUnit, titolo nel report) e a fine run si contano i ritentativi. Utile con un server lento e `minScore`. Spento di default (equiv. CLI `--lighthouse-retry` / `--no-lighthouse-retry`) |
| `lighthouseLocalStorage` | booleano | `false` | Con `lighthouse`: nella scheda di Lighthouse si copia anche il `localStorage` della vista, oltre a cookie e `sessionStorage`. Per le app che vi tengono il contesto scelto dopo il login (es. l'organizzazione corrente): senza, Lighthouse misura la pagina di scelta. Spento di default (equiv. CLI `--lighthouse-local-storage` / `--no-…`) |
| `flowSkipRetry` | booleano | `false` | Flow con `skipIfMissing`: se la sentinella non compare in tempo, prima di saltare il flow si ricarica una volta la pagina di partenza. Con un server lento un flow con i dati presenti risultava saltato. A fine run si contano i flow avviati al secondo tentativo. Spento di default (equiv. CLI `--flow-skip-retry` / `--no-flow-skip-retry`) |
| `equalAccessKeyboardConfirm` | booleano | `true` | Con `equalAccess` e `keyboardWalk` entrambi attivi: i casi da verificare di IBM sul fuoco (`style_focus_visible` «il fuoco si vede?», `element_tabbable_unobscured` «è coperto?», `element_tabbable_visible` «diventa visibile?») a cui il percorso col Tab ha già risposto **sullo stesso elemento** (abbinato con l'XPath dato da IBM) e con esito positivo escono dai da verificare: niente screenshot né verifica manuale. Restano nel report, in un elenco a parte per vista («confermati dal percorso col Tab», con la misura che li conferma), e in `summary.json` (`equalAccess.confermatiDaTab`). Gli elementi che il Tab non raggiunge, o con misura negativa, restano da verificare; non tocca il gate. Il criterio è quello del percorso col Tab (l'aspetto cambia in modo misurabile): più debole di un controllo a occhio. Senza uno dei due controlli non ha effetto (equiv. CLI `--equal-access-keyboard-confirm` / `--no-equal-access-keyboard-confirm`) |
| `languageParts` | oggetto | — | **3.1.2**: espressioni regolari per lingua, `{ "it": ["Accedendo accetti"], "en": ["\\b(the\|your)\\b"] }`. Un testo (o un `aria-label`, `placeholder`, `title`, valore di un pulsante) che corrisponde a un'espressione della lingua L, dentro una parte di pagina la cui lingua (l'attributo `lang` più vicino) non è L, è una violazione |
| `failOn` | stringa | `serious` | Gate axe (`critical`\|`serious`\|`moderate`\|`minor`\|`none`) — **globale** |
| `failOnNameless` | booleano | `true` | Gate: fallisce se elementi interattivi senza nome — **globale**. Attivo di suo: un comando annunciato col solo ruolo è inservibile a chi non vede lo schermo. Si spegne con `false` |
| `failOnScreenReader` | booleano | `false` | Gate: fallisce se il virtual screen reader produce annunci col solo ruolo — **globale**. Richiede `screenReader` |
| `failOnEqualAccess` | booleano | `false` | Gate del secondo motore: fallisce se IBM Equal Access trova violazioni — **globale**. I casi da verificare non contano; una vista su cui il motore non riesce a girare (dopo un secondo tentativo) è un esito non verificabile. Vale sulle viste dei target con `equalAccess`. Le violazioni vanno nel SARIF a livello `error` e in Sonar. Spento di default: su un'applicazione nuova il motore va prima conosciuto, poi si accende perché i difetti corretti non tornino |
| `failOnEmpty` | booleano | `true` | Gate: fallisce se una vista è stata analizzata **vuota**, cioè con l'albero di accessibilità senza alcun nodo — **globale**. Una vista così non si è renderizzata (backend irraggiungibile, sessione persa, errore dell'app, tempi): su una pagina bianca nessuna regola può fallire, quindi il suo esito pulito è falso. Lo strumento attende una volta (5 s) prima di analizzarla; se resta vuota la segnala nel log, nel report (riga e riquadro dedicato), in `summary.json` (`vuota`, `emptyViews`) e come test fallito nel JUnit. Si spegne con `false` |
| `failOnHttpError` | booleano | `false` | Gate: fallisce se una vista è arrivata con stato HTTP **≥ 400** — **globale**. Lo stato è quello del documento che ha caricato la vista (Navigation Timing); con un errore è stata esaminata la pagina d'errore dell'applicazione, di solito accessibile, e la vista voluta non è mai stata vista. Lo stato di ogni vista è sempre rilevato e riportato nel log, nel report (riga e riquadro dedicato), in `summary.json` (`httpStatus`, `httpErrorViews`), nel SARIF; con l'opzione accesa la vista è anche un test fallito nel JUnit. Spento di default, perché un'applicazione può rispondere di proposito con un 4xx a una pagina che si vuole esaminare (es. "non trovato") |
| `failOnSkipped` | booleano | `false` | Gate: fallisce se il perimetro previsto dal config non è coperto per intero (flow saltato, interrotto o in errore, pagina non analizzata, login non confermato) — **globale**. Spento, le voci restano segnalate nel riquadro "Perimetro non coperto" del report e come `skipped` nel JUnit; acceso, falliscono. Una vista dichiarata `optional` e assente non blocca: resta segnalata come prima. Utile in CI, con dati di prova fissi |
| `failOnMouseOnly` | booleano | `true` | Gate: fallisce se esistono comandi utilizzabili col solo mouse — **globale**. È l'unico gate attivo di suo: un comando che risponde al clic ma non alla tastiera è un difetto oggettivo. Si spegne con `false` |
| `minScore` | 0..1 | *(nessuno)* | Gate Lighthouse a soglia — **globale** |
| `noFlows` | booleano | `false` | Non eseguire i `flows` |
| `falsePositives` | stringa | — | File `.json` (o directory di `.json`) con i falsi positivi dichiarati; percorso relativo alla dir del config, oppure assoluto. Per axe si applica **solo** agli `incomplete`; le voci con `"engine": "equalAccess"` anche alle violazioni del secondo motore. Vedi [`GUIDA-falsi-positivi.md`](GUIDA-falsi-positivi.md) |
| `showIncomplete` | booleano | `true` | Mostra la colonna/sezione "Da verificare" (incomplete axe) nel report HTML — **globale** (equiv. CLI `--no-incomplete`) |
| `insecure` | booleano | `true` | Ignora errori certificato HTTPS |
| `locale` | stringa | — | Lingua del browser, es. `"it-IT"` (equiv. CLI `--locale`): imposta `navigator.language` e `Accept-Language`. Serve alle app che scelgono la lingua dell'interfaccia dal browser: il Chromium di CI è in inglese, e senza `locale` si analizzerebbe una variante che gli utenti non vedono. Per-target; quello globale (CLI o `defaults`) vale anche per la scheda di Lighthouse, che non eredita quello del target |
| `loginBase` | stringa | — | Indirizzo dell'applicazione su cui si fa il login, quando non è quella di `--base` (equiv. CLI `--login-base`): il `loginPath` relativo si accoda a questo invece che a `--base`. Vedi [Login su un'altra applicazione](#login-su-unaltra-applicazione-loginpath-assoluto-o-loginbase) |
| `productVersion` | stringa | — | Versione del prodotto in prova, riportata nel report e in `summary.json` — **globale** (equiv. CLI `--product-version`, env `A11Y_PRODUCT_VERSION`). Dichiarativa: nessuno strumento esterno può dedurla |

> I controlli `reflow`, `textSpacing`, `keyboardWalk` e `languageParts` producono violazioni nel formato di axe
> (id `gova11y-…`, tag del criterio WCAG): compaiono nel report, in JUnit, SARIF e Sonar e contano per `failOn`.
> Se su una vista non riescono a misurare (la pagina si ricarica o non risponde durante la misura) si
> ripetono una volta, purché la pagina sia ancora la stessa; se falliscono ancora, la vista resta senza esito
> per quel controllo e il gate non è superato ("esito non verificabile"), come per Lighthouse senza punteggio.
> Sono spenti di default perché cambierebbero gli esiti delle applicazioni già in scansione.

> `failOn`, `failOnNameless`, `failOnMouseOnly`, `failOnEmpty`, `failOnHttpError`, `failOnSkipped`, `failOnScreenReader`, `failOnEqualAccess`, `minScore`, `showIncomplete`, `productVersion` sono **globali**: il gate è complessivo e il
> report è aggregato su tutti i target, quindi vanno in `defaults`; un override per-target non si applica.

## Oggetto target

```jsonc
"console": {
  "name": "govwayConsole",              // etichetta del target nei report
  "enabled": true,                       // false = target saltato
  "loginPath": "/govwayConsole/",       // path della pagina di login (relativo a --base, o URL assoluto)
  "contextPath": "/govwayConsole/",     // prefisso per il crawl (segue solo link di questo path)
  "sourceHint": "…/loginAS.jsp",        // file sorgente su cui Sonar aggancia (approssimato) le issue

  "user": "amministratore",              // utenza (meglio via env A11Y_<TARGET>_USER)
  "pass": "…",                            // password — SCONSIGLIATO nel file: usa env/secret

  "login":   { … },                      // selettori del form di login (vedi sotto)
  "postLogin": { "steps": [ … ] },       // azioni dopo il login (es. selezione organizzazione)

  "navWait": "networkidle",              // waitUntil per goto: networkidle|load|domcontentloaded
  "navDelayMs": 0,                        // attesa extra (ms) dopo ogni navigazione
  "viewport": { "width": 1366, "height": 900 },
  "extraHTTPHeaders": { "X-Auth": "${A11Y_APP_PRINCIPAL}" }, // header aggiuntivi (es. auth di test SPA); ${NOME} = variabile d'ambiente NOME

  "nextPage": { "selector": "…", "max": 1 }, // elenchi paginati: esamina anche le pagine successive (vedi sotto)

  "pages": [ … ],                        // viste da scansionare sempre (deterministiche)
  "flows": [ … ]                         // navigazioni scriptate (dettagli/report)
  // + eventuali override dei parametri del blocco defaults (tags, crawl, screenReader, …)
}
```

### `nextPage` — pagine successive degli elenchi

Un elenco paginato mostra nella prima pagina solo una parte dei record: le righe che cadono più
avanti (un esito, uno stato, un tipo diverso) non verrebbero mai esaminate. Con `nextPage`, dopo la
prima pagina il tool preme il comando di pagina successiva e scansiona la pagina dopo come vista a sé
(`<nome>/pagina-2`, …). Vale per le viste di `pages[]`, per le voci di `scanMenu` che aprono un
elenco con righe (la voce viene riaperta dopo dettaglio e ricorsione) e per lo stato finale dei flow
senza step `scan` espliciti (es. i risultati di una ricerca).

| Chiave | Descrizione |
|---|---|
| `selector` | **obbligatorio**: il comando di pagina successiva. Deve trovarlo **solo quando è attivo**: all'ultima pagina di solito non è un collegamento o è disabilitato (un elemento disabilitato ferma comunque il passaggio) |
| `max` | pagine in più da esaminare; default 1 |
| `back` | opzionale: comando di pagina precedente, premuto una volta per ogni pagina in più per riportare l'elenco alla prima. Serve alle applicazioni che ricordano in sessione la pagina dell'elenco e se ne lasciano condizionare altrove (es. una console che, ferma sulla seconda pagina, risponde vuota alla propria radice) |
| `wait`, `waitQuietMs`, `delayMs`, `timeoutMs` | attese dopo il clic, come negli step; `wait` predefinito `networkidle` |

Il selettore dipende dalla libreria di componenti dell'applicazione e per questo sta nel target: il
tool non ne ha uno predefinito.

### `login`

| Chiave | Descrizione |
|---|---|
| `usernameSelector` | selettore CSS del campo utente (lista separata da virgola = fallback) |
| `passwordSelector` | selettore CSS del campo password |
| `submitSelector` | selettore CSS del bottone di invio |
| `successUrlIncludes` | sottostringa attesa nell'URL post-login (check soft): dopo l'invio del form si aspetta che compaia, fino a `successWaitMs` |
| `successWaitMs` | attesa massima (ms) dell'URL post-login (default 15000): il primo login di un'app appena avviata può rispondere dopo diversi secondi |
| `waitMs` | timeout (ms) di attesa del campo utente (default 8000) |

Se il campo utente non viene trovato, il login viene **saltato** (utile se già autenticati/SSO).
Usa **selettori stabili** (name/id/classe), non id generati dai framework.

#### Login su un'altra applicazione (`loginPath` assoluto o `loginBase`)

`loginPath` può essere un URL assoluto (`http://…` / `https://…`): il login avviene su quella
pagina, le `pages` e i `flows` restano relativi a `--base`. Serve quando l'applicazione da
scansionare non ha un login proprio e usa la sessione di un'altra, come le app ospitate da un
portale (shell) che le autentica: in sviluppo ognuna gira sulla sua porta (es. `:4201`) e si
autentica con la sessione del portale (`:4200`).

```jsonc
"loginPath": "http://localhost:4200/auth/login",     // login sul portale
"login": { "usernameSelector": "#username", "passwordSelector": "#password",
           "submitSelector": "button[type='submit']", "successUrlIncludes": "select-organization" }
// --base http://localhost:4201  →  pages e flows sull'app
```

Funziona perché i cookie dipendono dall'**host** e non dalla porta: la sessione aperta su
`localhost:4200` viene inviata anche a `localhost:4201`. Su host diversi (es. `app.example.it` e
`login.example.it`) il cookie non viene condiviso e il login non vale. Con il login altrove,
`contextPath` e la pagina di partenza del crawl ricadono sulla radice di `--base`; i passi di
`postLogin` partono dalla pagina in cui il login è terminato (per esempio la scelta
dell'organizzazione sul portale).

L'indirizzo dell'applicazione di login si può tenere fuori dal percorso con `loginBase` (nel target,
nei `defaults` o da CLI `--login-base`): il `loginPath` resta relativo e si accoda a `loginBase`
invece che a `--base`. Così lo stesso config vale in ambienti diversi cambiando solo l'opzione, come
`--base`. `loginBase` può contenere anche un percorso; un `loginPath` assoluto resta com'è.

```jsonc
"loginBase": "http://localhost:4200",                // default per lo sviluppo locale
"loginPath": "/auth/login",
// in collaudo:  --base https://collaudo.example.it/app --login-base https://collaudo.example.it/shell
```

### `postLogin.steps[]`

Azioni eseguite subito dopo il login, prima delle scansioni (es. una SPA che chiede di scegliere
un'organizzazione). Stessi tipi di step dei `flows` (vedi sotto). Con `optional: true` un fallimento
non interrompe.

### `pages[]`

Elenco esplicito e versionato delle viste da scansionare sempre (copertura **deterministica**, ideale
per il gate in CI).

```jsonc
"pages": [
  { "name": "welcome", "path": "/app/welcome" },
  { "name": "allarmi", "path": "/app/allarmi", "optional": true }   // può mancare: vedi sotto
]
```

`"optional": true` (su una pagina o su un flow) dichiara una vista che può mancare in alcune
installazioni, per esempio un modulo spento. Se manca (flow saltato per `skipIfMissing`, pagina che
rimanda a una vista già analizzata) non diventa un risultato SARIF, che Jenkins Warnings e Code
Scanning conterebbero come segnalazione; negli altri report resta nel perimetro non coperto, marcata
come opzionale. Un flow opzionale interrotto da un passo non riuscito resta un risultato SARIF.

### `flows[]` — navigazione scriptata

Raggiungono viste **non navigabili via URL** (dietro postback/AJAX): dettagli, report generati, tab.

```jsonc
"flows": [
  {
    "name": "dettaglio",                 // etichetta (compare come flow:<name>/… nei report)
    "start": "/app/lista",               // URL di partenza (onora navWait/navDelayMs del target)
    "skipIfMissing": "#tabella",         // se il selettore manca sulla start page, salta il flow
    "skipIfMissingTimeoutMs": 8000,      // attesa max per la sentinella (liste async); default 8000
    "optional": true,                    // opzionale: se saltato non va in SARIF (vedi pages[])
    "sourceHint": "…/dettaglio.xhtml",   // opzionale: override del sourceHint per questo flow
    "steps": [ … ]                        // sequenza di azioni + scansioni
  }
]
```

#### Tipi di `step`

| Step | Effetto |
|---|---|
| `{ "goto": "<path>" }` | Naviga a un URL: un path è relativo a `--base`, un URL assoluto (`http(s)://…`) si apre così com'è (es. un link ricevuto per email, un IdP su un'altra origine). Anche `start` del flow accetta un URL assoluto |
| `{ "click": "<selettore CSS>" }` | Click (supporta `:has()`, `:text-is()`, `:text-matches()` di Playwright). In `:text-matches("…")` Playwright interpreta gli escape della stringa: nel JSON una classe come `\s` va scritta `\\\\s` (il valore deve contenere `\\s`), altrimenti diventa una semplice `s` e la regex non trova nulla |
| `{ "clickText": "<testo>", "exact": true }` | Click sul primo elemento con quel testo |
| `{ "fill": { "selector": "…", "value": "…" } }` | Compila un campo |
| `{ "upload": { "selector": "…", "files": ["…"] } }` | Carica uno o più file in un `input[type=file]`. I percorsi relativi si risolvono sulla directory del config; un file mancante interrompe lo step |
| `{ "fill": { "selector": "…", "env": "A11Y_…" } }` | Compila un campo con il valore di una **variabile d'ambiente** (vedi sotto) |
| `{ "select": { "selector": "…", "value": "…" } }` | Sceglie un'opzione per testo: su `<select>` nativa per etichetta; su una tendina (ng-select, combobox ARIA) apre il controllo e clicca l'opzione con ruolo `option` il cui nome contiene il testo (`"exact": true` per l'uguaglianza). Accetta `"env"` al posto di `"value"` |
| `{ "postMessage": { … } }` | Invia il messaggio (qualsiasi valore JSON) alla finestra della pagina con `window.postMessage`, come la **shell che ospita l'app in un iframe**. Serve alle app incorporate che ricevono dalla shell il contesto (es. l'organizzazione scelta nel portale): scansionate sulla loro porta, senza la shell, resterebbero ferme in attesa. Funziona con le app che non verificano la provenienza del messaggio. Va ripetuto in ogni flow che ne ha bisogno (ogni flow parte da una sessione nuova) |
| `{ "wait": "networkidle" \| "<selettore>" }` | Attesa (load-state o comparsa selettore) |
| `{ "waitQuietMs": <ms> }` | Attende che il **DOM smetta di cambiare** per quel tratto. Serve dove la rete è già a riposo ma la vista si sta ancora costruendo nel browser (grafici, contenuti disegnati da script). Oltre `timeoutMs` si prosegue comunque |
| `{ "focus": "<selettore>" }` | Porta il focus sull'elemento |
| `{ "press": "<tasto>" }` | Preme un tasto (`Enter`, `Escape`, `Tab`, `Shift+Tab`, …) sull'elemento con il focus. Con `focus` riproduce l'uso da tastiera di un comando, per analizzare lo stato che ne risulta (un menu aperto con Invio, chiuso con Esc) |
| `{ "clearCookies": true }` | Cancella i cookie della sessione del flow |
| `{ "back": true }` / `{ "reload": true }` | Torna alla pagina precedente / ricarica. Con `clearCookies` portano l'app negli stati di sessione scaduta o persa |
| `{ "script": "file.mjs#funzione", "args": { … } }` | Esegue una funzione JavaScript accanto al config, per le viste che nessun passo dichiarativo raggiunge (vedi sotto). **Solo nei flow** |
| `{ "scan": "<etichetta>" }` | **Scansiona lo stato corrente** (permette più scan in un flow) |
| `{ "scan": "<etichetta>", "lighthouse": false, "lighthouseNote": "<motivo>" }` | Come sopra, ma **senza Lighthouse** per questa sola vista: serve quando l'URL raggiunto ha cambiato lo stato (es. un collegamento che sposta una voce con una GET), perché Lighthouse lo ricaricherebbe ripetendo l'azione. Nel report la vista risulta "escluso", con il motivo |
| `{ "scan": "<etichetta>", "include": "<selettore CSS>" }` | Come sopra, ma axe analizza **solo** la parte indicata: per gli stati in cui un elemento sovrapposto (es. una tendina aperta) copre per costruzione il resto della vista, che si analizza comunque a riposo |
| `{ "scanTabs": "<selettore>" }` | Scopre i tab a runtime, clicca e scansiona ognuno |
| `{ "scanOptions": { "selector": "…", "name": "…", "skip": "<regex>" } }` | Scopre a runtime le opzioni di un `<select>` nativo, le sceglie una alla volta e scansiona lo stato prodotto da ognuna. `name` antepone un prefisso al nome delle viste, `skip` esclude le opzioni il cui testo corrisponde (es. il segnaposto). Accetta anche la sola stringa del selettore |
| `{ "scanCharts": { … } }` | Enumera icone-report di una griglia, genera e scansiona ognuna |
| `{ "scanFormVariants": { … } }` | Varia i campi del form della vista corrente (assi incrociati e lineari, come in `scanCharts`) e scansiona ogni combinazione |
| `{ "scanMenu": [ … ] }` | Enumera a runtime le voci di uno o più menù, naviga e scansiona ognuna |

In `fill` e `select` il campo si indica con `"selector"` (CSS) oppure con `"label"`, cioè per **nome
accessibile** (etichetta associata o `aria-label`), confrontato per sottostringa; `"labelExact": true`
chiede l'uguaglianza. L'etichetta serve dove l'id del campo è generato a ogni rendering
(es. `lnk-form-field-<uuid>`): il nome accessibile resta stabile, e se manca è già un difetto.

Opzione del flow `"lighthouse": false`: esclude Lighthouse dalle viste di quel flow, che risultano "escluso" nel report e non contano per `minScore`. Serve nei flow che inviano un form protetto da token anti-CSRF: l'audit ricarica la vista in una scheda separata con la stessa sessione, l'applicazione rinnova il token e l'invio successivo del flow viene rifiutato.

Modificatori comuni per ogni step: `delayMs` (attesa extra), `timeoutMs`, `optional: true` (se
fallisce non interrompe il flow), `desc` (etichetta nei log), `sourceHint`.

Se un flow non ha step `scan`/`scanTabs`/`scanCharts`/`scanFormVariants`, scansiona lo **stato finale**.

#### Passo `script`

Per le viste che i passi dichiarativi non raggiungono: un'email da leggere e un suo link da seguire,
un codice TOTP da calcolare, un autenticatore WebAuthn virtuale, una chiamata alle API di
amministrazione. La logica resta nella cartella del target, lo strumento non ne sa nulla.

- `"script": "passi.mjs#funzione"`; senza `#` si usa l'`export default`.
- Il file si risolve sulla **directory del config e deve stare al suo interno**: un percorso che
  ne esce (o assoluto) interrompe il flow.
- La funzione riceve un oggetto con:

| Campo | |
|---|---|
| `page` | la pagina del flow |
| `args` | il valore di `args` del passo (`{}` se assente) |
| `base` | il `--base` |
| `target`, `browser` | il target e il browser Playwright |
| `scan(nome, { page, sourceHint })` | analizza lo stato corrente; la vista si chiama `flow:<flow>/<nome>` come con il passo `scan`. Con `page` analizza un'altra pagina |
| `newPage()` | apre una sessione separata (stesse opzioni del flow: locale, header, viewport), chiusa a fine flow. Serve per un secondo utente o una visita senza cookie |
| `runStep(passo, page?)` | esegue un passo dichiarativo dentro lo script |

Opzioni di `scan(nome, { … })`:

| Opzione | |
|---|---|
| `page` | analizza questa pagina invece di quella del flow |
| `include` | selettore CSS: axe analizza solo quella parte della vista, come `include` del passo `scan` |
| `keyboard: false` | salta il percorso col Tab (`keyboardWalk`) per questa vista: serve quando lo script vuole ancora usare lo stato corrente (un menu aperto), che il Tab cambierebbe |
| `problemi` | verifiche fatte dallo script, aggiunte come violazioni della vista: `[{ "criterio": "2.1.1", "messaggio": "Il menu non si apre con Invio", "selettore": "#menu", "impatto": "serious" }]` (`impatto` predefinito `serious`). Diventano violazioni `gova11y-script-<criterio>` |

```js
// targets/<app>/passi.mjs
export async function dueViste({ page, scan, newPage, base, args }) {
  await scan('prima');
  const altra = await newPage();
  await altra.goto(base + args.path);
  await scan('seconda', { page: altra });
}
```

Un errore nello script vale come quello di un altro passo: interrompe il flow, salvo `optional: true`.
Dopo lo script si applicano i modificatori `wait`/`delayMs`.

#### Valori dei campi da variabili d'ambiente (`env`)

I dati con cui si compila un modulo (un codice fiscale, una motivazione) possono essere personali
anche quando sono di collaudo, mentre il config è versionato e condiviso. Nei passi `fill` e
`select` si dichiara quindi, al posto del valore, il **nome** della variabile da cui leggerlo:

```jsonc
{ "fill":   { "selector": "#codice_fiscale", "env": "A11Y_APP_CF" } },
{ "select": { "selector": "ng-select[formcontrolname='reason_id']", "env": "A11Y_APP_MOTIVAZIONE" } }
```

- **Le variabili richieste si ricavano dai passi**: non c'è un elenco da mantenere. Se ne manca
  anche una, il flow viene **saltato** prima del login, con l'elenco dei nomi mancanti
  (`flow 'x' saltato: variabili d'ambiente mancanti A11Y_…`). Il resto del target gira comunque,
  per esempio in una CI che non dispone dei dati di test.
- **Il valore non compare mai nei report**: l'analisi fotografa la pagina con i campi compilati,
  quindi ogni occorrenza dei valori letti dall'ambiente viene sostituita con `***` nei log e in tutti
  i file di output (`axe-results.json`, `aria-tree/`, `report.html`, SARIF, Sonar, JUnit), in chiaro
  e nelle forme codificate per JSON, XML e HTML. I valori più corti di 3 caratteri non vengono
  mascherati, perché comparirebbero ovunque.
- **Il mascheramento copre solo i valori noti**: se il flow invia il modulo e scansiona una pagina
  di **risultati** (dati anagrafici, ISEE, imprese restituiti dai servizi), quei dati finiscono nei
  report così come sono. I report di quei flow vanno trattati come **sensibili** anche con dati di
  collaudo: niente artifact CI pubblici, una cartella `--out` dedicata.
- Più tipi di modulo si coprono con **più flow**, ognuno con i suoi campi e le sue variabili (per
  esempio un dossier per persona fisica e uno per impresa): si aggiungono nel config, senza toccare
  il codice.

#### Config di `scanCharts`

| Chiave | Descrizione |
|---|---|
| `grid` | URL della griglia con le icone-report |
| `icon` | **obbligatorio**: selettore delle icone da cliccare |
| `generate` | **obbligatorio**: selettore del pulsante "genera report" |
| `label` | selettore del testo-tipo dentro l'icona (per l'etichetta); default `span` |
| `field` | come si riconoscono i campi del form e come se ne aprono le opzioni (vedi sotto). Obbligatorio **solo** se si dichiarano assi da iterare |
| `productAxes` | assi **incrociati fra loro**: pattern confrontati con etichetta e valore del campo, oppure il token `required` che designa ogni campo obbligatorio |
| `linearAxes` | assi variati **una voce alla volta**, con gli altri campi al valore predefinito: per ciò che cambia i dati ma non l'impaginazione (incrociarlo moltiplicherebbe il tempo senza produrre strutture nuove) |
| `maxViews` | tetto di viste generate dallo step; default 400 |
| `limit` | opzionale: scansiona solo i primi N report (campionamento in sviluppo) |
| `dimensionField`, `dimensionSkip`, `dimensionOption` | nomi precedenti, un solo asse incrociato; `dimensionOption` equivale a `field.option` |

I campi del form si scoprono **a runtime** da etichetta, valore corrente e obbligatorietà: nulla è
cablato. Il blocco `field` dice soltanto *come sono fatti* i campi nell'applicazione in prova —
dipende dalla libreria di componenti (comboBox di una libreria, `select` nativa, widget proprietario),
non da questo strumento, e per questo non ha valori predefiniti.

| Chiave di `field` | Descrizione |
|---|---|
| `selector` | selettore dei campi del form da variare |
| `idSuffix` | parte finale dell'id da togliere per ottenere la **radice** dell'id del campo |
| `toggle` | selettore del comando che apre l'elenco delle opzioni; `#{base}` = radice dell'id |
| `list` | selettore del contenitore delle opzioni; `#{base}` = radice dell'id |
| `option` | selettore della singola opzione dentro `list` |
| `group` | opzionale: blocco che racchiude etichetta e campo (per leggere l'etichetta) |
| `label` | opzionale: selettore dell'etichetta dentro `group`; default `label` |
| `requiredMarker` | opzionale: selettore del marcatore di obbligatorietà dentro `group` (es. l'asterisco) |

```jsonc
"field": {
  "selector": "input[id$=comboboxField]",   // comboBox RichFaces
  "idSuffix": "comboboxField",
  "group": "div.prop",
  "requiredMarker": "label em",
  "toggle": "##{base}comboboxButton",       // '#' del selettore + segnaposto '#{base}'
  "list":   "##{base}list",
  "option": ".rich-combobox-item"
}
```

Senza assi da iterare (`productAxes` e `linearAxes` assenti) non c'è nulla da scoprire nel form: lo
step apre ogni report e lo scansiona, e `field` non serve. Se invece gli assi ci sono e manca una
chiave obbligatoria, lo step viene **saltato** con un avviso che la nomina: meglio una lacuna
dichiarata che un selettore di un'altra applicazione usato come ripiego.

#### Config di `scanFormVariants`

Il motore delle varianti di `scanCharts`, senza la griglia dei report: per le viste che si
ridisegnano a ogni scelta (un cruscotto con periodo, profilo e tipo) o che si generano con un
comando. I campi della vista corrente si scoprono a runtime e le combinazioni degli assi si
scansionano una per una; per ognuna la vista viene **riaperta dall'URL in cui il passo è
cominciato**, così ogni scelta parte dallo stato predefinito.

| Chiave | Descrizione |
|---|---|
| `field` | **obbligatorio**: come sono fatti i campi, con le stesse chiavi di `scanCharts` (`selector`, `idSuffix`, `toggle`, `list`, `option`, e opzionali `group`, `label`, `requiredMarker`) |
| `productAxes` | assi incrociati fra loro (pattern su etichetta e valore, oppure `required`) |
| `linearAxes` | assi variati una voce alla volta, con gli altri al predefinito |
| `submit` | opzionale: comando da premere dopo le scelte, per le viste che si generano su richiesta |
| `ready` | opzionale: selettore da attendere dopo la riapertura della vista |
| `fixed` | opzionale: campi portati a un valore fisso prima di ogni combinazione, `{ "<pattern>": "<opzione>" }` (pattern su etichetta e valore, come gli assi). Es. un periodo ampio, perché i risultati non siano vuoti |
| `reveal` | opzionale: comando che rende visibili i campi quando, riaperta la vista, sono nascosti (es. il riquadro dei filtri ricordato chiuso dopo una ricerca); si preme solo se nessun campo visibile corrisponde agli assi |
| `skip` | opzionale: regex delle opzioni da non scegliere |
| `name` | opzionale: prefisso del nome delle viste |
| `maxViews` | tetto di viste; default 400 |

Serve almeno un asse; un campo con una sola opzione non è un asse. Senza `field` completo il passo
viene saltato con un avviso. Le attese (`wait`, `waitQuietMs`, `timeoutMs`, `delayMs`) sono quelle
dello step e si applicano dopo ogni combinazione.

```jsonc
{ "scanFormVariants": {
    "productAxes": ["Periodo", "Profilo", "Tipo"],
    "maxViews": 150,
    "field": { "selector": "input[id$=comboboxField]", "idSuffix": "comboboxField", "group": "div.prop",
               "toggle": "##{base}comboboxButton", "list": "##{base}list", "option": ".rich-combobox-item" } },
  "wait": "networkidle", "waitQuietMs": 3000, "timeoutMs": 20000 }
```

#### Config di `scanMenu`

Naviga **dinamicamente** le voci di uno o più menù (nessuna label/URL cablata: enumera a runtime).
Valore: una stringa (selettore voci), un oggetto, o un **array** di menù. Ogni menù:

| Chiave | Descrizione |
|---|---|
| `item` (o `menuItem`) | **obbligatorio**: selettore delle voci del menù (es. GovWay `#menuct a.voceMenuRC`); senza, il menù viene saltato con un avviso |
| `open` | opzionale: selettore da cliccare per **aprire un dropdown** prima di enumerare/cliccare |
| `listRow` | opzionale: selettore del **primo elemento** di una lista → entra nel dettaglio (es. `[id^='entry_']`) |
| `detailEdit` | opzionale: dal dettaglio, segue ogni **matita/edit-link** e scansiona il form di modifica (es. `a.edit-link`). I link con `target=_blank` (**newTab**) sono gestiti come popup: scansiona la nuova scheda e la chiude |
| `detailMenu` | opzionale: dropdown **3-puntini** sul dettaglio: `{ open, item }` → segue ogni azione (enumerate a runtime, variano per oggetto) |
| `detailConfig` | opzionale: bottone **CONFIGURA** → entra nel wizard e lo scansiona; se `recurse` è attivo, **esplora ricorsivamente** anche il wizard (Controllo Accessi, Validazione, Trasformazioni…). Non avanza tra gli step né salva |
| `recurse` | opzionale: dal dettaglio, **esplorazione ricorsiva "solo navigazione"**: `{ depth, max, skip, tabs }` → segue i link `<a href>` (matite, count-link tipo Soggetti(0)/Ruoli(0)…) ovunque, con dedup su URL normalizzato (token di sessione ignorati); su ogni pagina **espande e scansiona i tab client-side** (`tabs`, default `.ui-tabs-nav a`; `false` per disattivare). **Non** tocca form/checkbox/SALVA. `depth` = profondità, `max` = tetto pagine per dettaglio, `skip` = regex azioni da escludere (sostituisce quella predefinita: per aggiungere un'esclusione riportare anche i valori di default). `fromItem: true` (default `false`): se la voce di menu non apre un elenco con righe (`listRow` assente o senza elementi: pagine di soli collegamenti, form, elenchi vuoti) la ricorsione parte dalla pagina della voce stessa, con gli stessi limiti e filtri. `excludeLinks` (selettore CSS, default nessuno): link da **non seguire**, tipicamente menu e intestazione dell'applicazione, che porterebbero la ricorsione fuori dalla sezione che sta esplorando (es. GovWay: `"#menuct a, a.td2PageHeader, a.voceMenuRC"`). `configMax` (default: nessuno, la ricorsione da CONFIGURA usa il limite `max` del dettaglio): limite proprio della ricorsione dalla pagina aperta da `detailConfig`; senza, se la ricorsione dal dettaglio esaurisce il limite la pagina di configurazione resta inesplorata (il dedup resta condiviso). `mutating` (regex sull'URL, default nessuna): link che **cambiano lo stato** con una GET, per esempio le frecce che riordinano un elenco e ricreano le voci con identificativi nuovi. Vengono seguiti **dopo** tutti gli altri link della pagina, i cui URL restano così validi; prima di ciascuno la pagina viene riaperta e i suoi link riletti, e si segue quello nella stessa posizione, con gli identificativi aggiornati. La vista risultante è scansionata senza Lighthouse (ricaricarne l'URL ripeterebbe l'azione; nel report risulta "escluso" con il motivo) e non si ricorre da essa. Copre anche il wizard CONFIGURA (vedi `detailConfig`) |
| `skip` | opzionale: regex di voci da saltare (per testo o href) |

Le voci di **logout** sono **sempre saltate** (guardia universale: non deautenticarsi). Ogni voce →
`flow:<nome>/<slug-etichetta>`. Esempio (menù sinistro + menù utente e Profili come dropdown):

```jsonc
"scanMenu": [
  { "item": "#menuct a.voceMenuRC" },
  { "open": "#menuUtente",   "item": "#menuUtente_menu a" },
  { "open": "#menuModalita", "item": "#menuModalita_menu a" }
]
```

> **Principio:** non cablare etichette testuali dove è possibile **scoprirle a runtime**
> (`scanTabs`, `scanCharts`, `scanFormVariants`, `scanMenu`), così il tool resta robusto ai cambi di label o all'aggiunta
> di viste/voci.

## Credenziali e sicurezza

Non mettere password nel file, né dati personali nei passi dei flow: per i valori dei campi usa
`"env"` (vedi *Valori dei campi da variabili d'ambiente*). Ordine di risoluzione credenziali:
**env per-target** `A11Y_<TARGET>_USER/PASS` **>** `user`/`pass`
in config **>** globali `--user/--pass` / `A11Y_USER/PASS`. In CI usa i secret.

Vedi anche: `GUIDA-esecuzione.md` (parametri CLI) e `config-schema.annotato.yaml` (struttura commentata).

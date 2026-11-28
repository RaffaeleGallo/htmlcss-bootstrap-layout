# Bootstrap 5 Responsive Grid — Boolean

Riproduzione di un layout responsive a griglia con **Bootstrap 5** seguendo l'approccio **mobile-first** e la gerarchia `container > row > col`.

## Passo 1: struttura iniziale e intestazione

- Inizializzata la repository locale con `.gitignore` (`.DS_Store`).
- Collegato `bootstrap.min.css` (v5.3.8) via CDN nell'`<head>`.
- Impostata l'intestazione centrata (`<h1>` e sottotitolo `.lead .text-secondary`) e il `<main>` con `.container` pronto ad accogliere la griglia, senza alterare i margini di `.container`.

**Controllo nel browser**: aprendo `index.html` devono comparire il titolo centrato *"Bootstrap 5 Responsive Grid"* e il sottotitolo grigio leggero subito sotto, ben distanziati dal bordo superiore.

## Passo 2: layout mobile-first delle 3 righe

- Costruite le tre righe rispettando la struttura `container > row > col`.
- Nessun margine alterato su `.container`, `.row` o `.col-*`: lo spazio verticale tra i blocchi è gestito da un `<div class="mb-4">` esterno alle prime due `.row`.
- Disposizione mobile iniziale (`< 768px`), prima della semplificazione con `row-cols-*` descritta al Passo 4:
  - **Riga 1**: 2 blocchi impilati a larghezza intera (`col-12`), con sfondi `bg-light` e `bg-secondary`.
  - **Riga 2**: 2 blocchi affiancati a metà larghezza (`col-6`, `bg-primary` e `bg-success`) e il terzo sotto a larghezza intera (`col-12`, `bg-danger`).
  - **Riga 3**: 4 blocchi a metà larghezza (`col-6` → griglia 2×2), con sfondi `bg-info`, `bg-warning`, `bg-dark` e `bg-light`.

**Controllo nel browser**: lo screenshot di riferimento `mobile.png` del docente è stato catturato a `627px` di larghezza (fascia `sm ≥ 576px`, dove `.container` ha `max-width: 540px`). Sotto `576px` (`xs`), `.container` passa a `width: 100%` e il margine negativo orizzontale di `.row` (`-12px`) annulla il padding di `.container`, portando gli sfondi delle colonne a toccare i bordi della finestra: per mantenere respiro laterale anche sotto `576px` senza alterare `.container`, `.row` o `.col`, è stato applicato `px-3 px-sm-0` su `<main>`.

## Passo 3: breakpoint per tablet (`md`) e desktop (`lg`)

- Nella versione iniziale, prima del bonus del Passo 4, aggiunte le classi responsive seguendo il principio mobile-first (ogni breakpoint vale da quella soglia in su finché non viene sovrascritto):
  - **Riga 1**: `col-12 col-md-6 col-lg-4` sulla prima colonna e `col-12 col-md-6 col-lg-8` sulla seconda (`50%/50%` da `768px`, `33%/67%` da `992px`).
  - **Riga 2**: `col-md-4` su tutte e tre le colonne (un terzo ciascuna da `768px` in poi, coprendo sia tablet sia desktop senza ripetere `col-lg-4`).
  - **Riga 3**: `col-md-3` su tutte e quattro le colonne (un quarto ciascuna da `768px` in poi).
- Aggiunto `css/style.css` con la variabile `:root { --bs-body-font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif; }` per personalizzare il font globale. Il browser sceglie il primo font disponibile: questa lista non garantisce la stessa resa o gli stessi a capo su sistemi operativi diversi.

**Controllo nel browser**:
- Mobile: `< 768px` (es. `627px` come `mobile.png` o `500px`).
- Tablet (`md`): tra `768px` e `991px` (es. `958px` come `tablet.png`).
- Desktop (`lg` e superiori): `≥ 992px` (es. `1336px` come `desktop.png`).

## Passo 4 (Bonus): centralizzazione di `text-white` e uso di `row-cols-*`

1. **Centralizzazione del testo bianco**:
   - Poiché **7 colonne su 9** hanno testo bianco e l'intestazione `<header>` è esterna a `<main>`, `text-white` è stato definito **una sola volta** su `<main>` (invece di ripeterlo 7 volte).
   - Soltanto le **2 eccezioni** con sfondo chiaro (`bg-light`, cioè *Riga 1 - Colonna 1* e *Riga 3 - Colonna 4*) sovrascrivono il colore ereditato tramite `text-dark`.
2. **Semplificazione delle righe con `row-cols-*`**:
   - **Riga 3**: `<div class="row row-cols-2 row-cols-md-4">` imposta direttamente dalla riga 2 colonne su mobile e 4 da `md` in su; le singole colonne usano semplicemente `col` (eliminando 4 ripetizioni di `col-6 col-md-3`).
   - **Riga 2**: `<div class="row row-cols-2 row-cols-md-3">` gestisce la divisione a metà su mobile e in terzi da `md` in su; le prime due colonne usano `col`, mentre la terza mantiene solo l'eccezione mobile `col-12` (sovrascritta automaticamente da `row-cols-md-3` da `768px` in poi).
   - **Riga 1**: `<div class="row row-cols-1 row-cols-md-2">` gestisce mobile (1 colonna) e tablet (2 colonne uguali), lasciando sulle singole colonne soltanto la ripartizione asimmetrica desktop (`col-lg-4` e `col-lg-8`).

## Revisione e verifiche per la consegna

- Rimossa la microregolazione `letter-spacing` degli `h2`: la spaziatura dei caratteri usa il valore normale.
- Ripristinato il margine inferiore standard del sottotitolo (1rem, normalmente 16px), rimuovendo `mb-0`, per aumentare la distanza tra intestazione e griglia. Il margine riguarda il paragrafo, non container, righe o colonne.
- Conservati i colori del riferimento, compreso il testo bianco su giallo e azzurro. In un progetto destinato all'uso reale questi abbinamenti richiederebbero una revisione del contrasto.

Gli screenshot forniti prima della revisione mostrano la disposizione prevista a 440px, 1032px e 1440px. Il preset iPad a 1032px attiva già `lg`: il nome del dispositivo non determina il breakpoint.

Dopo le modifiche, ricaricare la pagina e controllare:

| Larghezza viewport | Prima riga | Seconda riga | Terza riga |
| --- | --- | --- | --- |
| 440px e 627px | Due blocchi impilati | Due metà e un blocco intero sotto | 2 × 2 |
| 958px | Due metà | Tre colonne uguali | Quattro colonne uguali |
| 1336px e 1440px | Un terzo e due terzi | Tre colonne uguali | Quattro colonne uguali |

Per un confronto con gli allegati del docente usare 627px, 958px e 1336px. Controllare anche 767/768px e 991/992px per osservare i cambi di disposizione, e 320px per verificare la leggibilità su schermi stretti. Verificare che non compaia scorrimento orizzontale.

Gli screenshot successivi alla prima revisione, a 958px e 1032px, confermano rispettivamente la prima riga a metà/metà e a un terzo/due terzi, la seconda a tre colonne e la terza a quattro. A 958px i numeri dei titoli dell’ultima riga vanno a capo, come nel riferimento del docente. Dopo il ripristino finale di `index.html`, ricaricare la pagina per ricontrollare la spaziatura del sottotitolo. Le altre larghezze elencate rimangono una checklist di controllo, non prove già eseguite sulla revisione finale.

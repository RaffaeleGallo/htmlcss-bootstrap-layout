# Bootstrap 5 Responsive Grid — Boolean

Riproduzione di un layout responsive a griglia con **Bootstrap 5** seguendo l'approccio **mobile-first** e la gerarchia `container > row > col`.

## Passo 1: struttura iniziale e intestazione

- Inizializzata la repository locale con `.gitignore` (`.DS_Store`).
- Collegato `bootstrap.min.css` (v5.3.8) via CDN nell'`<head>`.
- Impostata l'intestazione centrata (`<h1>` e sottotitolo `.lead .text-secondary`) e il `<main>` con `.container` pronto ad accogliere la griglia, senza alterare i margini di `.container`.

**Controllo nel browser**: aprendo `index.html` devono comparire il titolo centrato *"Bootstrap 5 Responsive Grid"* e il sottotitolo grigio leggero subito sotto, ben distanziati dal bordo superiore.

## Passo 2: layout mobile-first delle 3 righe

- Costruite le tre righe rispettando la struttura `container > row > col`.
- Nessun margine alterato su `.container`, `.row` o `.col-*`: lo spazio verticale tra i blocchi è gestito da un `<div class="mb-4">` esterno a ciascuna `.row`.
- Disposizione mobile (`< 768px`):
  - **Riga 1**: 2 blocchi impilati a larghezza intera (`col-12`), con sfondi `bg-light` e `bg-secondary`.
  - **Riga 2**: 2 blocchi affiancati a metà larghezza (`col-6`, `bg-primary` e `bg-success`) e il terzo sotto a larghezza intera (`col-12`, `bg-danger`).
  - **Riga 3**: 4 blocchi a metà larghezza (`col-6` → griglia 2×2), con sfondi `bg-info`, `bg-warning`, `bg-dark` e `bg-light`.

**Controllo nel browser**: lo screenshot di riferimento `mobile.png` del docente è stato catturato a `627px` di larghezza (fascia `sm ≥ 576px`, dove `.container` ha `max-width: 540px`). Sotto `576px` (`xs`), `.container` passa a `width: 100%` e il margine negativo orizzontale di `.row` (`-12px`) annulla il padding di `.container`, portando gli sfondi delle colonne a toccare i bordi della finestra: per mantenere respiro laterale anche sotto `576px` senza alterare `.container`, `.row` o `.col`, è stato applicato `px-3 px-sm-0` su `<main>`.

## Passo 3: breakpoint per tablet (`md`) e desktop (`lg`)

- Aggiunte le classi responsive seguendo il principio mobile-first (ogni breakpoint vale da quella soglia in su finché non viene sovrascritto):
  - **Riga 1**: `col-12 col-md-6 col-lg-4` sulla prima colonna e `col-12 col-md-6 col-lg-8` sulla seconda (`50%/50%` da `768px`, `33%/67%` da `992px`).
  - **Riga 2**: `col-md-4` su tutte e tre le colonne (un terzo ciascuna da `768px` in poi, coprendo sia tablet sia desktop senza ripetere `col-lg-4`).
  - **Riga 3**: `col-md-3` su tutte e quattro le colonne (un quarto ciascuna da `768px` in poi).
- Aggiunto `css/style.css` con la variabile `:root { --bs-body-font-family: "Segoe UI", "Helvetica Neue", Arial, sans-serif; }` per uniformare su macOS i numeri tabulari dei titoli (`Colonna 1–4`) e il numero di righe dei paragrafi rispetto agli screenshot di riferimento generati su Windows.

**Controllo nel browser**:
- Mobile: `< 768px` (es. `627px` come `mobile.png` o `500px`).
- Tablet (`md`): tra `768px` e `991px` (es. `958px` come `tablet.png`).
- Desktop (`lg`/`xl`): `≥ 992px` (es. `1336px` come `desktop.png`).



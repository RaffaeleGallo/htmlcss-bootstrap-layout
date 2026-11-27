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

**Controllo nel browser**: ridimensionando la finestra sotto `768px` (es. `500px`–`600px` negli strumenti sviluppatore), la pagina deve coincidere con `mobile.png`.


# PlanEsy – sito "in costruzione" (www.planesy.eu)

Pagina singola statica, deploy su Netlify da repository GitHub pubblica.

## Regole del progetto

- **Mai commit né push: li fa Alessandro dal Terminale.**
- Solo HTML + CSS vanilla. **Nessun JavaScript** (la CSP lo blocca comunque).
- **Niente CDN né Google Fonts**: font e immagini stanno nel progetto (`fonts/`, `img/`).
- Niente `package.json` né `node_modules` nella cartella del progetto. Se serve uno
  strumento npm, usarlo in una cartella temporanea fuori dal progetto.
- CSP stretta in `netlify.toml` (`style-src 'self'`): **niente attributi `style`
  inline né blocchi `<style>`** nell'HTML; tutto in `css/style.css`.
- Link esterni con `target="_blank" rel="noopener noreferrer"`; icone social con `aria-label`.
- Immagini sempre con `width`/`height`. Cache delle immagini e dei font: 7 giorni senza
  `immutable`; se si sostituisce un'immagine conviene cambiarle nome.
- `riferimento/` contiene solo il mockup approvato: è in `.gitignore` e non va usato nel sito.
- Non cancellare `img/twin-a-logo.jpg` e `img/planesy-logo.png` (non usati, ma da tenere).

## File

| File | Ruolo |
|---|---|
| `index.html` | pagina |
| `css/style.css` | stili (mobile first, desktop da 1100 px) |
| `fonts/` | Poppins 400/500/700 e Fredoka 700 (woff2, latin) + `OFL.txt` |
| `img/` | sfondi, dispositivi, og-image, favicon, logo Twin-A |
| `site.webmanifest`, `robots.txt`, `sitemap.xml` | meta |
| `netlify.toml` | redirect, header di sicurezza, cache |

## Colori

| Uso | Colore |
|---|---|
| Blu logo / link / icona email | `#0A4DD9` |
| Arancio ("easy") | `#FF6400` |
| Testi scuri | `#10265A` |
| Testi secondari | `#4A5878` |
| Nastro cantiere | `#FFC400` / `#1A1A1A` |

## Font

- Poppins Regular 400, Medium 500, Bold 700.
- Fredoka Bold 700 solo per la parola "easy".

## Layout

- **Mobile (< 1100 px)**: colonna centrata, max 560 px: sfondo `sfondo-mobile-4x5.jpg`
  (con logo) → slogan → card → dispositivi (`dispositivi-700`) → footer su due righe.
- **Desktop (≥ 1100 px)**: `.page` con `aspect-ratio: 2576/1438`, larghezza
  `min(100vw, 100svh × 1,791)`, centrato; fuori dal contenitore lo sfondo sfocato
  (`body::before`). Il footer resta sempre nella finestra.

### Coordinate su desktop (canvas 2576×1438) – DA RITARARE SE CAMBIA LO SFONDO

`%` = percentuale del contenitore; `1cqw` = 1% della larghezza del contenitore.

| Elemento | Posizione e misure |
|---|---|
| Slogan (h1) | x 4,66%; linee di base y 10,4% / 17,5% / 23,4%; Poppins 700 2,48cqw `#10265A`; "easy" Fredoka 700 3,88cqw `#FF6400` |
| Dispositivi | left 4,96%, top 26,65%, width 31,29% |
| Card | left 57,84%, top 69,82%, width 33,77%, height 17,94%; raggio 1,32cqw; nastri alti 1cqw |
| Testi card | 1,94cqw Bold `#10265A` · 1,2cqw Regular `#4A5878` · 1,16cqw Medium `#0A4DD9` (min 12 px) |
| Footer | top 91,1%, height 8,9%, `rgba(255,255,255,.78)`, bordo sup. 1px `rgba(10,77,217,.16)` |
| Icone social | tonde 2,48cqw, gap 0,62cqw (passo 3,1cqw), da x 4,66% |
| Icona email | in flex dopo le icone social, gap 2,16cqw; poi `info@planesy.eu` 1,2cqw Medium |
| Twin-A | margine destro 4,66%; "A product by" 1,2cqw + logo alto 2,4cqw |

Il logo PlanEsy è dentro lo sfondo (circa x 62–87%, y 28–67%).

## Link esterni già impostati

- Instagram: https://www.instagram.com/planesy.app
- Facebook: https://www.facebook.com/share/19pUfZmNp8/
- Sito Twin-A ("A product by" + logo): https://twin-a.com
- Email: mailto:info@planesy.eu

## DA SOSTITUIRE PRIMA DEL DEPLOY

- **YouTube (canale previsto per dicembre 2026)**: oggi l'icona NON è visibile.
  In `index.html`, dentro `<ul class="social">`, il `<li>` di YouTube è chiuso in un
  commento HTML preceduto da
  `<!-- YOUTUBE: riattivare quando il canale è online, sostituendo l'URL -->`.
  Per riattivarla:
  1. togliere le righe `<!--` e `-->` attorno al `<li>` di YouTube (lasciare il commento-nota o cancellarlo);
  2. sostituire `https://www.youtube.com/@DA_COMPLETARE` con l'URL reale del canale;
  3. nient'altro: il footer è in flex con gap, l'email si sposta da sola (desktop e mobile).

Controllo rapido: `grep -n DA_COMPLETARE index.html` deve trovare solo la riga
dentro il commento YouTube (e nulla dopo la riattivazione).

## Fase 2 (gennaio 2027) – non ora

Punti già segnati con commenti HTML in `index.html`:

- `<!-- FASE 2 (gen 2027): badge App Store e Google Play sotto la card -->`
- `<!-- FASE 2 (gen 2027): Privacy · Termini · P.IVA · sede -->` (seconda riga del footer)

Su desktop la card e il footer occupano già il 30% basso: i badge e la seconda riga del
footer richiederanno di ritarare le coordinate.

## Anteprima locale

```
cd ~/Desktop/planesy-sito
python3 -m http.server 8080
# aprire http://localhost:8080
```

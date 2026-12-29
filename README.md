# @rozlouceni/tokens

Design tokeny značky Rozloučení (paleta Eternal Blue). Jediný zdroj pravdy pro barvy, rodiny písma a stíny ve všech zónách:

| Zóna | Repo |
|---|---|
| rozlouceni.cz | `rozlouceni` |
| moje.rozlouceni.cz | `rozlouceni-moje` |
| app.rozlouceni.cz | `rozlouceni-app` |

Vyžaduje Tailwind CSS v4. Balíček nemá build ani závislosti, jsou to CSS soubory.

## Co je uvnitř

| Soubor | Obsah |
|---|---|
| `tokens.css` | hodnoty jako CSS proměnné na `:root` |
| `theme.css` | napojení na Tailwind (`@theme inline`), vzniknou utility `bg-surface`, `text-on-surface-muted`, `shadow-card`, `font-display` … |
| `fonts.css` | `@font-face` pro Gelicu (Vite zóny) |
| `components.css` | sdílené komponentové třídy (`btn-primary`, `btn-secondary`, `card`, `input-field`, `field-label`, `field-note`, `badge`, `section-label`) |
| `index.css` | importuje `tokens.css` a `theme.css` |

## Instalace

Verze se připíná na tag, zóna se tedy nezmění sama od sebe.

```bash
pnpm add github:jankyzlink/rozlouceni-design#v1.0.0
# web (npm):
npm install github:jankyzlink/rozlouceni-design#v1.0.0
```

## Použití

V hlavním CSS souboru zóny, hned za importem Tailwindu:

```css
@import "tailwindcss";
@import "@rozlouceni/tokens";
```

### Písma

Nadpisové písmo je **Gelica** (řezy Regular 400, Light 300, Italic). Soubory WOFF2 jsou v `assets/fonts/`. Běžný text zůstává Inter.

- **Vite zóny**: `@import "@rozlouceni/tokens/fonts.css";` — načte `@font-face` pro Gelicu.
- **Next.js zóny**: `next/font/local` s WOFF2 soubory z balíčku, proměnná `--font-gelica` na `<html>`, `display: "swap"`.

Bez vlastního písma se nadpisy vykreslí Georgií (fallback).

### Loga

Soubory SVG jsou v `assets/logo/`. Všechna mají výšku 68 a stejnou ochrannou zónu, takže se dají zaměnit bez úpravy rozměrů.

| Soubor | Značka |
|---|---|
| `logo-rozlouceni-horizontalni-zakladni.svg` | Rozloučení (CZ), 304 × 68 |
| `logo-rozlucenie-horizontalni-zakladni.svg` | Rozlúčenie (SK), 296 × 68 |
| `logo-mojerozlouceni-horizontalni-zakladni.svg` | Moje rozloučení, 440 × 68 |

Import ze zóny: `@rozlouceni/tokens/assets/logo/logo-rozlucenie-horizontalni-zakladni.svg`.

### Komponentové třídy

Soubor `components.css` obsahuje sdílené třídy pro tlačítka, karty, pole a štítky. Import je volitelný — stávající weby ho nemusí přidávat.

```css
@import "tailwindcss";
@import "@rozlouceni/tokens";
@import "@rozlouceni/tokens/components.css";
```

Soubor neimportuje tokeny sám — zóna je musí importovat před ním. Třídy používají utility z `theme.css` (`bg-button-primary`, `text-on-surface` apod.).

### Vlastní hodnoty zóny

Zóna smí token přepsat nebo přidat vlastní, vždy **za** importem:

```css
@import "@rozlouceni/tokens";

.dark {
  --color-surface: #0E0E30;
}

:root { --color-surface-family: #F0E8D8; }
@theme inline { --color-surface-family: var(--color-surface-family); }
```

Co se týká jen jedné zóny (tmavý režim a provozní barvy app, barvy hodnocení na webu), do balíčku nepatří.

## Změna tokenu

1. Uprav hodnotu v `tokens.css`. Nový token přidej i do `theme.css`.
2. `npm run check` — kontrast textových tokenů vůči plochám musí projít (WCAG AA, 4,5:1).
3. Zvedni `version` v `package.json`, commitni, vytvoř tag `vX.Y.Z` a pushni i s tagem.
4. V každé zóně zvedni verzi v `package.json` a projdi ji vizuálně.

Verzování: nový token = minor, změna hodnoty = minor, přejmenování nebo odebrání = major.

## Odchylka od původního webu

`--color-on-surface-muted` je `#5E5E8C`, ne původních `#6C6C9C`. Původní hodnota měla na bílé kontrast 4,41:1 a neprošla WCAG AA.

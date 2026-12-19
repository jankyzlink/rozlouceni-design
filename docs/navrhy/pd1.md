# PD1 — Rozbor: komponentové třídy pro @rozlouceni/tokens 1.4.0

Zdroje:
- `rozlouceni-partneri`, větev `pt1`, `docs/navrhy/pt1.md` oddíl D
- `rozlouceni` (web), `portal/src/index.css` — `@layer components` (ř. 256–444), `@theme inline` (ř. 5–232), `@layer base` (ř. 234–254)
- `rozlouceni-design` — `tokens.css`, `theme.css` (balíček v1.3.0)

---

## A. Třídy z oddílu D — použité proměnné a dostupnost v balíčku

### 1. `.btn-primary` (web ř. 257–266)

```css
@apply bg-button-primary text-button-primary-text font-body font-semibold px-8 py-3.5 rounded-lg
       border border-transparent shadow-none
       hover:bg-button-primary-hover hover:shadow-none
       transition-all duration-300 ease-out
       focus:outline-none focus:ring-2 focus:ring-button-primary/50 focus:ring-offset-2 focus:ring-offset-surface
       active:scale-[0.98] cursor-pointer text-caption-lg
       disabled:opacity-50 disabled:cursor-not-allowed;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--color-button-primary` | ✅ | `#141452` |
| `--color-button-primary-text` | ✅ | `#FFFFFF` |
| `--color-button-primary-hover` | ✅ | `#1E1E64` |
| `--color-surface` (ring-offset) | ✅ | `#EEF3F8` |
| `--font-body` | ✅ | `var(--font-inter, "Inter"), …` |
| `--text-caption-lg` | ✅ | `0.875rem / 1.25rem` |

**Všechny proměnné jsou v balíčku.**

### 2. `.btn-secondary` (web ř. 276–283)

```css
@apply bg-white border border-border-strong text-button-primary font-body font-medium px-8 py-3.5 rounded-lg
       shadow-[0_1px_3px_rgba(0,0,0,0.08)]
       hover:bg-on-surface/5 hover:border-on-surface/40 transition-all duration-300 ease-out
       focus:outline-none focus:ring-2 focus:ring-on-surface/20 focus:ring-offset-2 focus:ring-offset-surface
       active:scale-[0.98] cursor-pointer text-caption-lg
       disabled:opacity-50 disabled:cursor-not-allowed;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--color-border-strong` | ✅ | `rgba(20, 20, 82, 0.15)` |
| `--color-button-primary` (text) | ✅ | `#141452` |
| `--color-on-surface` (hover bg, border, ring) | ✅ | `#141452` |
| `--color-surface` (ring-offset) | ✅ | `#EEF3F8` |
| `--font-body` | ✅ | viz výše |
| `--text-caption-lg` | ✅ | viz výše |

**Všechny proměnné jsou v balíčku.**

### 3. `.card` (web ř. 321–325)

```css
@apply bg-surface-raised rounded-2xl border border-border p-8
       shadow-[0_2px_8px_rgba(0,0,0,0.04)]
       transition-all duration-300 ease-out;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--color-surface-raised` | ✅ | `#FFFFFF` |
| `--color-border` | ✅ | `rgba(20, 20, 82, 0.08)` |

**Všechny proměnné jsou v balíčku.** Stín je hardcoded v `shadow-[…]`, nepoužívá token `--shadow-card` (ten má ale shodnou hodnotu `0 2px 8px rgba(0,0,0,0.04)`).

### 4. `.input-field` (web ř. 335–341)

```css
@apply w-full bg-surface-raised border-2 border-on-surface/20 rounded-xl px-4 py-3
       font-body text-on-surface placeholder:text-on-surface-muted/50
       hover:border-on-surface/40
       focus:outline-none focus:ring-2 focus:ring-border-focus focus:border-border-active/50
       transition-all duration-200 text-body-sm;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--color-surface-raised` | ✅ | `#FFFFFF` |
| `--color-on-surface` (border, text, hover) | ✅ | `#141452` |
| `--color-on-surface-muted` (placeholder) | ✅ | `#5E5E8C` |
| `--color-border-focus` | ✅ | `rgba(82, 82, 163, 0.30)` |
| `--color-border-active` | ✅ | `#5252A3` |
| `--font-body` | ✅ | viz výše |
| `--text-body-sm` | ✅ | `1rem / 1.5rem` |

**Všechny proměnné jsou v balíčku.**

### 5. `.field-note` (web ř. 343–346)

```css
@apply font-body text-caption-lg text-on-surface-secondary mt-2 leading-snug;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--font-body` | ✅ | viz výše |
| `--text-caption-lg` | ✅ | `0.875rem / 1.25rem` |
| `--color-on-surface-secondary` | ✅ | `#383870` |

**Všechny proměnné jsou v balíčku.**

### 6. `.field-label` (web ř. 348–351)

```css
@apply block font-body text-caption-lg font-medium text-on-surface mb-1.5;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--font-body` | ✅ | viz výše |
| `--text-caption-lg` | ✅ | `0.875rem / 1.25rem` |
| `--color-on-surface` | ✅ | `#141452` |

**Všechny proměnné jsou v balíčku.**

### 7. `.section-label` (web ř. 419–434)

```css
@apply font-body text-caption-sm font-semibold tracking-[0.15em] uppercase
       text-section-label mb-3 inline-block px-2 py-0.5;
background-image: linear-gradient(
  to right,
  transparent 0%,
  rgba(20, 20, 82, 0.06) 8%,
  rgba(20, 20, 82, 0.08) 30%,
  rgba(20, 20, 82, 0.07) 70%,
  rgba(20, 20, 82, 0.06) 92%,
  transparent 100%
);
background-position: 0 60%;
background-size: 100% 55%;
background-repeat: no-repeat;
border-radius: 2px;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--font-body` | ✅ | viz výše |
| `--text-caption-sm` | ✅ | `0.6875rem / 1.125rem` |
| `--color-section-label` | ✅ | `#2E2E90` |

**Všechny proměnné z Tailwind utilit jsou v balíčku.**

Pozor: `background-image` obsahuje hardcoded `rgba(20, 20, 82, …)` — to je barva `--color-on-surface` (#141452 = rgb(20, 20, 82)), ale není to odkaz na token. Třída se přebírá beze změny, takže se to přenese tak, jak je. Pokud se v budoucnu změní on-surface barva v balíčku, zvýraznění štítku se nezmění automaticky.

### 8. `.badge` (web ř. 381–383)

```css
@apply inline-flex items-center px-3 py-1 rounded-full text-caption-md
       font-medium font-body tracking-wide;
```

| Proměnná | V balíčku? | Hodnota v balíčku |
|---|---|---|
| `--font-body` | ✅ | viz výše |
| `--text-caption-md` | ✅ | `0.75rem / 1.125rem` |

**Všechny proměnné jsou v balíčku.** Třída nenastavuje barvy — ty se řeší na místě použití (Tailwind utility `bg-…`, `text-…`).

### Souhrn oddílu A

Všech 8 tříd používá výhradně proměnné, které v balíčku 1.3.0 existují. **Do `tokens.css` ani `theme.css` není potřeba přidávat žádné nové proměnné kvůli těmto třídám.**

---

## B. Aktivní a zakomentované proměnné v `@theme inline` webu

### Zakomentované palety (ř. 7–194)

Pět alternativních barevných palet. Všechny jsou kompletně zakomentované:

| Paleta | Řádky | Stav |
|---|---|---|
| Blue/Indigo (hue ~240°) | 7–41 | zakomentovaná |
| Violet (hue ~270°) | 43–77 | zakomentovaná |
| Deep Purple (hue ~282°) | 79–113 | zakomentovaná |
| Plum (hue ~298°) | 115–153 | zakomentovaná |
| Mono (black & white) | 155–194 | zakomentovaná |

Tyto palety jsou mimo rozsah a nemají vliv na třídy.

### Aktivní proměnné (ř. 5–6, 196–232 — "Deep Navy")

**Přepis tokenu z balíčku** (1 proměnná):

| Proměnná | Hodnota v balíčku | Hodnota na webu | Poznámka |
|---|---|---|---|
| `--font-display` | `var(--font-gelica, "Gelica"), Georgia, "Times New Roman", serif` | `"Bricolage Grotesque", Georgia, "Times New Roman", sans-serif` | Web přepisuje nadpisové písmo na Bricolage Grotesque. Také mění `serif` na `sans-serif`. |

**Čistě zónové proměnné** (neexistují v balíčku, žádný přepis):

| Proměnná | Hodnota | Poznámka |
|---|---|---|
| `--color-gold` | `#4848A0` | Značková paleta webu |
| `--color-gold-light` | `#6060A8` | |
| `--color-gold-dark` | `#1E1E64` | |
| `--color-purple` | `#141452` | |
| `--color-purple-medium` | `#303060` | |
| `--color-purple-light` | `#5858A0` | |
| `--color-olive` | `#1A1A56` | |
| `--color-button-dark` | `#141452` | Tmavé tlačítko (jen web) |
| `--color-button-dark-hover` | `#1E1E64` | |
| `--color-highlight` | `#5252A3` | |
| `--color-surface-sand` | `#E0E0F0` | |
| `--color-gold-warm` | `#B0B0D8` | |
| `--color-pink-warm` | `rgba(237, 187, 242, 0.4)` | |
| `--color-pink-warm-hover` | `rgba(237, 187, 242, 0.9)` | |
| `--color-pink-solid` | `#EDBBF2` | |
| `--color-pink-solid-hover` | `#F5D4F8` | |
| `--color-rating-bg` | `rgba(216, 245, 188, 0.45)` | |
| `--color-green-inverse` | `#8CD867` | |
| `--color-green-inverse-muted` | `rgba(140, 216, 103, 0.25)` | |
| `--color-star-filled` | `#5A9A3C` | |
| `--color-star-empty` | `#E0E0EC` | |

**Žádná z těchto zónových proměnných není potřeba pro 8 tříd z oddílu D.** Používají je pouze třídy mimo rozsah (`.btn-dark`, `.btn-pink`, `.badge-gold` apod.).

### Rozhodnutí k potvrzení

Jediný přepis tokenu z balíčku je `--font-display`. Třídy z oddílu D ho nepoužívají (všechny odkazují na `font-body`), takže na `components.css` nemá vliv. Microsite si stejně nastaví `--font-display` po svém.

**→ Žádná změna hodnot v `tokens.css` ani `theme.css` není potřeba.**

---

## C. Závislosti na `@layer base` webu

Web definuje v `@layer base` (ř. 234–254) tři pravidla:

### 1. `body` (ř. 235–241)

```css
body {
  font-family: var(--font-body);
  color: var(--color-on-surface);
  background-color: var(--color-surface);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

Třídy z oddílu D na tomto pravidle přímo nestojí — `.btn-primary`, `.input-field` atd. si nastavují `font-body` samy. Ale microsite ho bezpochyby potřebuje, aby tělo stránky mělo správné písmo, barvu a pozadí.

**Kam patří:** Každá zóna si nastaví sama. Je to jednořádkový základ, který se může lišit (např. app má tmavý režim). Nepatří do `components.css` ani jinam do balíčku.

### 2. Nadpisy `h1–h6` (ř. 243–248)

```css
h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-display);
  font-weight: 400;
  letter-spacing: -0.01em;
  font-synthesis: none;
}
```

Třídy z oddílu D toto přímo nepoužívají, ale nadpisy uvnitř stránky (mimo `.card`, `.section-label` apod.) potřebují patkové písmo.

**Kam patří:** Opět záležitost zóny. Microsite si nadpisový styl nastaví sama. Web navíc přepisuje `--font-display` na Bricolage Grotesque — microsite může chtít jinou hodnotu.

### 3. `::selection` (ř. 250–253)

```css
::selection {
  background-color: rgba(20, 20, 82, 0.2);
  color: var(--color-on-surface);
}
```

Na třídy z oddílu D nemá vliv. Jde o vizuální detail specifický pro zónu.

**Kam patří:** Zóna si nastaví sama.

### Souhrn oddílu C

Žádné pravidlo z `@layer base` webu nepatří do balíčku. Třídy z oddílu D na nich nezávisí. Microsite si tyto základní styly (`body`, nadpisy, `::selection`) nastaví ve svém `index.css`.

---

## D. Konzumenti balíčku a připnuté verze

| Repo | Zóna | Připnutá verze | Poznámka |
|---|---|---|---|
| `rozlouceni` (portal) | rozlouceni.cz | `github:jankyzlink/rozlouceni-design#main` | Plovoucí — sleduje `main`, ne tag. Lock aktuálně na posledním commitu `main`. |
| `rozlouceni-moje` | moje.rozlouceni.cz | `git+…#v1.2.0` | Připnuto na tag `v1.2.0`, lock na commitu `3d776bb`. Nevidí změny z v1.3.0. |
| `rozlouceni-partneri` | partneri.rozlouceni.cz | (zatím neexistuje) | Oddíl D uvádí `^1.4.0`. |
| `rozlouceni-app` | app.rozlouceni.cz | (nenalezeno v lokálních repech) | Repo existuje v `~/Projects/rozlouceni-app`, ale `package.json` neobsahuje odkaz na `rozlouceni-design`. |

### Důsledky pro verzi 1.4.0

- **rozlouceni (web):** Sleduje `main` → po pushnutí v1.4.0 a `npm install` dostane `components.css` automaticky. Import `components.css` ale musí web přidat explicitně — pokud ho nepřidá, nic se nezmění (index.css balíčku se nemění).
- **rozlouceni-moje:** Připnuto na `v1.2.0` → v1.4.0 ji neovlivní, dokud si verzi nezvedne.
- **rozlouceni-partneri:** Bude záviset na `^1.4.0` od začátku.
- **rozlouceni-app:** Balíček nepoužívá.

---

## Shrnutí

| Bod | Stav |
|---|---|
| Chybějící tokeny | Žádné — všech 8 tříd používá proměnné, které v balíčku 1.3.0 jsou |
| Přepisy z webu | 1× `--font-display` (Bricolage Grotesque místo Gelica) — nemá vliv na třídy |
| Nové tokeny pro `tokens.css` / `theme.css` | Žádné |
| Závislost na `@layer base` | Žádná — zóna si base styly nastaví sama |
| Dopad na stávající weby | Žádný — `index.css` balíčku se nemění |

**Další krok:** po schválení rozboru vytvořit `components.css` s 8 třídami převzatými beze změny z webu, přidat do `package.json` a `README.md`, verze 1.4.0.

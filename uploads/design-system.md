# Guido — Design System

---

## 1. Colori

### Palette principale

| Token | Hex | Uso |
|---|---|---|
| **Primary** | `#070808` | Testo principale, sfondi neri |
| **Negative** | `#ffffff` | Sfondi bianchi, testo su dark |
| **Secondary 1** | `#3c4144` | Testo secondario scuro |
| **Secondary 2** | `#788287` | Testo muted |
| **Secondary 3** | `#c3cfd5` | Bordi, divisori |
| **Secondary 4** | `#f5f8f9` | Sfondi pagina, disabled |
| **Color Main** | `#36a9e1` | Accent blu, CTA primari |
| **Color Secondary** | `#cceeff` | Accent blu chiaro, sfondi highlight |
| **Color Tertiary** | `#99deff` | Accent blu intermedio |
| **Destructive** | `var(--color_destructive_default)` | Errori, azioni pericolose (rosso) |

### Colori semantici (da option set UI Colors)
- `var(--color_primary_contrast_default)` → bianco (testo su sfondi scuri/colorati)
- `var(--color_OB001_default)` → Primary (#070808)
- `var(--color_OB002_default)` → Secondary 1
- `var(--color_OB003_default)` → Secondary 2
- `var(--color_OB004_default)` → Secondary 3
- `var(--color_OB005_default)` → Secondary 4
- `var(--color_OB006_default)` → sfondo pagina
- `var(--color_OB008_default)` → Color Main (blu)
- `var(--color_cnDzY_default)` → Secondary 4 (disabled bg)
- `var(--color_cnCqp_default)` → Color Secondary (hover bg)
- `var(--color_cmvoo_default)` → hover grigio leggero
- `var(--color_cnDAs_default)` → rosso chiaro (destructive light bg)

---

## 2. Tag Colors — Option Set

L'app usa un option set **Tag Colors** basato su Material Design con **17 colori**, ognuno con 10 sfumature (`050`–`900`) + varianti accent (`a100`–`a700`).

> Documentazione interna: https://openbuild.gitbook.io/manual/framework-elements/option-sets#tag-colors

### Come si usano

I tag e le label colorati seguono due combinazioni fisse:

| Combinazione | Sfondo | Testo / Icona | Effetto |
|---|---|---|---|
| **Light** | `050` (pastello chiarissimo) | `600` (tono medio-scuro) | Tag leggero, fondo quasi bianco |
| **Medium** | `100` (pastello) | `800` (tono scuro) | Tag con più contrasto |

Esempio con Green:
- Light → sfondo `#e8f5e9` (050), testo `#43a047` (600)
- Medium → sfondo `#c8e6c9` (100), testo `#2e7d32` (800)

Queste coppie garantiscono sempre **WCAG AA** di contrasto senza dover calcolare manualmente. In Bubble l'espressione è: `Tag Colors's [colore]'s 050` per il bg e `Tag Colors's [colore]'s 600` per il testo.

### Scala delle sfumature

Lo stile **BTN Icon Label S** e **Label** sfruttano questa logica. Anche lo stile **Summary Chip** parte da questa palette.

### Palette completa

| Colore | `050` (bg light) | `100` (bg medium) | `600` (testo light) | `800` (testo medium) |
|---|---|---|---|---|
| **Red** | `#ffebee` | `#ffcdd2` | `#e53935` | `#c62828` |
| **Pink** | `#fce4ec` | `#f8bbd0` | `#d81b60` | `#ad1457` |
| **Purple** | `#f3e5f5` | `#e1bee7` | `#8e24aa` | `#6a1b9a` |
| **Purple Deep** | `#ede7f6` | `#d1c4e9` | `#5e35b1` | `#4527a0` |
| **Indigo** | `#e8eaf6` | `#c5cae9` | `#3949ab` | `#283593` |
| **Blue** | `#e3f2fd` | `#bbdefb` | `#1e88e5` | `#1565c0` |
| **Blue Light** | `#e1f5fe` | `#b3e5fc` | `#039be5` | `#0277bd` |
| **Cyan** | `#e0f7fa` | `#b2ebf2` | `#00acc1` | `#00838f` |
| **Teal** | `#e0f2f1` | `#b2dfdb` | `#00897b` | `#00695c` |
| **Green** | `#e8f5e9` | `#c8e6c9` | `#43a047` | `#2e7d32` |
| **Green Light** | `#f1f8e9` | `#dcedc8` | `#7cb342` | `#558b2f` |
| **Lime** | `#f9fbe7` | `#f0f4c3` | `#c0ca33` | `#9e9d24` |
| **Amber** | `#fff8e1` | `#ffecb3` | `#ffb300` | `#ff8f00` |
| **Orange** | `#fff3e0` | `#ffe0b2` | `#fb8c00` | `#ef6c00` |
| **Orange Deep** | `#fbe9e7` | `#ffccbc` | `#f4511e` | `#d84315` |
| **Brown** | `#efebe9` | `#d7ccc8` | `#6d4c41` | `#4e342e` |
| **Grey** | `#fafafa` | `#f5f5f5` | `#757575` | `#424242` |

### Sfumature complete (per usi avanzati)

Ogni colore ha la scala `050 → 900`. Usare `300`–`500` per indicatori, grafici o sfondi intermedi. Usare `700`–`900` solo su sfondi bianchi o molto chiari. Le varianti accent (`a100`–`a700`) sono sature e vivaci, usarle con parsimonia per highlight o dot indicator.

---

## 3. Tipografia

### Font families

| Var | Font | Uso |
|---|---|---|
| `var(--font_OB001_default)` | **Barlow** | Titoli (H1–H8) |
| `var(--font_OB002_default)` | **Inter** | Corpo testo, input, form |
| `var(--font_OB003_default)` | **Inter 500** | Caption, navigazione |
| `var(--font_OB004_default)` | **Barlow** | Pulsanti |

### Scale Titoli (Barlow)

| Stile | Size | Weight | Letter-spacing | Line-height |
|---|---|---|---|---|
| H1 | 72px | 700 | -2 | 1.2 |
| H2 | 60px | 700 | -2 | 1.2 |
| H3 | 48px | 700 | -2 | 1.2 |
| H4 | 34px | 700 | -1 | 1.2 |
| H5 | 24px | 700 | -1 | 1.2 |
| H6 | 20px | 700 | -1 | 1.2 |
| H7 | 18px | 700 | -1 | 1.2 |
| H8 | 16px | 600 | -1 | 1.2 |

> Tutti in `#070808`. H2 usa `Color Main`. Tablet e mobile riducono la size.

### Scale Corpo (Inter)

| Stile | Size | Weight | Colore | Line-height |
|---|---|---|---|---|
| Body L Primary | 20px | 400 | #070808 | 1.5 |
| Body M Primary | 16px | 400 | #070808 | 1.5 |
| Body M Secondary 1 | 16px | 400 | #3c4144 | 1.5 |
| Body M Secondary 2 | 16px | 400 | #788287 | 1.5 |
| Body S Primary | 14px | 400 | #070808 | 1.5 |
| Body S Secondary 1 | 14px | 400 | #3c4144 | 1.5 |
| Body S Secondary 2 | 14px | 400 | #788287 | 1.5 |
| Body S Color Main | 14px | 400 | #36a9e1 | 1.5 |
| Body S Negative | 14px | 400 | #ffffff | 1.5 |
| Body XS Primary | 12px | 300 | #070808 | 1.5 |
| Body XS Secondary 2 | 12px | 300 | #788287 | 1.5 |

### Caption & Overline (Inter 500)

| Stile | Size | Colore | Line-height |
|---|---|---|---|
| Caption Primary | 12px | #070808 | 1.2 |
| Caption Secondary 1 | 12px | #3c4144 | 1.2 |
| Caption Secondary 2 | 12px | #788287 | 1.2 |
| Caption Color Main | 12px | #36a9e1 | 1.2 |
| Overline Primary | 12px | #070808 | — |
| Overline Secondary 2 | 12px | #788287 | — |

---

## 4. Pulsanti (più usati)

### Convenzioni generali
- **Border radius**: 10px (standard) / 20px (pill/chip)
- **Font**: Barlow
- **Transition**: ease 200ms su background
- **Disabled**: bg → Secondary 4 (`#f5f8f9`), testo/icona → Secondary 2/3
- **Mobile breakpoint**: font -2px, padding ridotto, icona 20px

---

### BTN Primary · L / M / S
Il pulsante principale dell'app. Sfondo nero pieno.

| Prop | L | M | S |
|---|---|---|---|
| Background | `#070808` | `#070808` | `#070808` |
| Font color | `#ffffff` | `#ffffff` | `#ffffff` |
| Font size | 20px | default | 12px |
| Font weight | 600 | 500 | 500 |
| Padding H | 20px | 15px | 15px |
| Padding V | 15px | 10px | 10px |
| Icon size | — | 22px | 16px |
| Hover | opacity 80% | opacity 80% | opacity 80% |
| Disabled | bg rgba(7,8,8,0.1), testo Primary | bg rgba(7,8,8,0.1) | bg Secondary 4 |

---

### BTN Secondary · L / M / S
Pulsante secondario. Sfondo bianco con bordo.

| Prop | L | M | S |
|---|---|---|---|
| Background | `#ffffff` | `#ffffff` | `#ffffff` |
| Border | `#babfc5` solid | Secondary 3 solid | `#babfc5` solid |
| Font color | `#3c4144` | Secondary 1 | `#3c4144` |
| Font weight | 600 | 500 | 600 |
| Font size | 20px | default | 12px |
| Hover | border → Primary | border → Primary | border → Primary |
| Disabled | bg Secondary 4, bordo Secondary 4 | bg Secondary 4 | bg Secondary 4 |

---

### BTN Color Main · L / M / S
CTA con accent blu.

| Prop | Valore |
|---|---|
| Background | `#36a9e1` |
| Border | Color Main solid |
| Font color | `var(--color_primary_contrast_default)` (bianco) |
| Font weight | 600 (L) / 500 (M/S) |
| Font size | 20px (L) / default (M) / 12px (S) |
| Icon size | — / 22px / 16px |
| Hover | bg → Color Tertiary, testo → Color Main |
| Disabled | bg Secondary 4, bordo Secondary 4 |

---

### BTN Color Secondary · L / M / S
Outline con accent blu.

| Prop | Valore |
|---|---|
| Background | none (trasparente) |
| Border | Color Main solid |
| Font color | Color Main |
| Icon color | Color Main |
| Hover | bg → Color Secondary (#cceeff), bordo Color Tertiary |
| Disabled | bg Secondary 4, bordo Secondary 4 |

Varianti: **No Border** (senza bordo) e **w/o Clickable** (hover gestito manualmente).

---

### BTN Transparent · L / M / S
Outline nero su sfondo trasparente.

| Prop | Valore |
|---|---|
| Background | `rgba(0,0,0,0)` |
| Border | `#070808` solid |
| Font color | `#070808` |
| Hover | bg → Primary, testo → bianco |
| Disabled (S) | bordo e testo → Secondary 2 |

---

### BTN Alert M — 3 varianti

| Stile | Background | Testo | Uso |
|---|---|---|---|
| **BTN Alert M** (filled) | Destructive red | Bianco | Azione distruttiva principale |
| **BTN Alert M Light** | Rosso chiaro `rgba(239,205,205,…)` | Destructive red | Avviso secondario |
| **BTN Alert M Transparent** | Nessuno | Destructive red | Ghost distruttivo |

Tutti: padding 10/15, Barlow 500, radius 10, icon 22px.

---

### BTN Icon · M / S
Pulsante solo icona. Il colore segue il ruolo utente.

| Prop | M | S |
|---|---|---|
| Background | bg ruolo utente (050 shade) | Secondary 4 |
| Icon color | ruolo (600 shade) | Secondary 2 |
| Icon size | 22px | 16px |
| Padding | 10px | 10px |
| Mobile | 6px padding, icon 20px | 6px padding, icon 16px |

---

### BTN Icon Secondary 3 / S
Ghost icon button con hover grigio.

| Prop | Valore |
|---|---|
| Background | none |
| Icon color | Secondary 3 |
| Font size | 12px |
| Hover | bg → hover grigio (#f0f0f0) |
| S: padding | 3px, icon 20px |

---

### BTN Navigation / Navigation Transparent
Per navigazione primaria nella sidebar o header.

| Stile | Background | Font/Icon color | Hover |
|---|---|---|---|
| Navigation | none, bg hint `#cceeff` | Secondary nav color | bg Color Secondary, testo Primary |
| Navigation Transparent | trasparente | Secondary 2 | bg → Primary, testo bianco |

Icon size 32px (Navigation), 22px (Transparent). Padding 10/15.

---

### BTN Tab Navigation H / V
Tabs orizzontali e verticali.

| Prop | H | V |
|---|---|---|
| Background | none | none |
| Indicatore attivo | bordo bottom 3px | bordo left 4px |
| Font color | Secondary 2 | Secondary 2 |
| Hover | bordo + testo → Color Main | bg Color Secondary 50%, testo Color Main |
| Padding | 7px top / 10px bottom / 5px H | 10px / 15px |

---

### BTN Vertical / Vertical S
Icona sopra il testo (stile quick-action).

| Prop | Vertical | Vertical S |
|---|---|---|
| Background | bianco | bianco |
| Border | Secondary 3 solid | Secondary 3 solid |
| Icon placement | top | top |
| Icon size | 22px | 16px |
| Font size | 12px | 11px |
| Hover | bordo → Primary | bordo → Primary |

---

### Menu Button / Menu Button Alert
Voci di menu contestuale (dropdown, context menu).

| Stile | Background | Font/Icon color | Hover bg |
|---|---|---|---|
| Menu Button | none (bg hint grigio) | Secondary 1 | hover grigio |
| Menu Button Alert | none | Destructive red | rosso chiaro 10% |

Padding 8px, radius 10, gap 20, Barlow 500.

---

### Label / Label XS
Chip/badge cliccabili.

| Stile | Background | Testo | Radius | Padding |
|---|---|---|---|---|
| Label | Color Secondary | Color Main | 20px | 5/10 |
| Label XS | Secondary 4 | Secondary 2 | 5px | 4/5 |

---

### BTN Icon Google · M / S / XS
Bottoni ghost con hover grigio. Usati per azioni inline discrete.

Background none, hover → grigio `cmvoo`. Icon/testo Secondary 1. Radius 20px. Padding: M 8px, S 8px, XS 6px.

---

### Button Alert Yellow M+
Variante warning gialla.

| Prop | Valore |
|---|---|
| Background | `rgba(250,181,21,0.2)` |
| Font/Icon color | `rgba(175,122,0,1)` |
| Hover | background → `rgba(250,181,21,0.4)` |
| Font size | 16px, Barlow 500 |
| Padding | 10/15 |

---

### Toggle
Toggle on/off. Icon placement right, icon size 40px. Stato disabled: icona → Secondary 3.

---

## 5. Form Elements

### INP Standard
```
Background: #ffffff
Border: Secondary 3 → Primary on focus/hover → Destructive on invalid
Border radius: 10px
Font: Inter 400, #3c4144
Padding H: 10px
Disabled: bg Secondary 4, bordo Secondary 3, testo Secondary 2
```

### INP Transparent
```
Background: trasparente · Border: none
Font: Inter 400, #3c4144
```

### DD Standard (Dropdown)
Identico a INP Standard. Hover/focus → bordo Primary.

### DD Transparent
Identico a INP Transparent.

### MINP Standard (Multiline)
Come INP Standard + `line-height 1.5`, `padding-top 13px`.

### MDD Standard (Multi-select)
Come INP Standard + `padding verticale 5px`.

### SB Standard (Autocomplete)
Come INP Standard + `placeholder-color Secondary 3`.

### DTP Standard (Date)
Come INP Standard. Disabled: sfondo Secondary 4, bordo tratteggiato.

### FU / PU Standard (File / Picture upload)
Come INP Standard + bordo tratteggiato 2px.

---

## 6. Gruppi (Group Styles)

### Contenitori piatti
| Stile | Background | Note |
|---|---|---|
| G Empty | nessuno | Contenitore trasparente base |
| G Empty Padding | nessuno | + padding 10/20 |
| G Primary | `#070808` | — |
| G Primary Rounded | `#070808` | radius 10, padding 20 |
| G Negative | `#ffffff` | — |
| G Negative Rounded | `#ffffff` | radius 10, padding 20 |
| G Secondary 4 | `#f5f8f9` | — |
| G Secondary 4 Rounded | `#f5f8f9` | radius 10, padding 20 |
| G Color Main | `#36a9e1` | — |
| G Color Secondary | `#cceeff` | — |
| G Color Secondary Rounded | `#cceeff` | radius 10, padding 20 |
| G Color Tertiary | `#99deff` | — |

### Card con elevation
| Stile | Shadow | Uso |
|---|---|---|
| G Negative Elevation S | blur 8, spread 1, rgba(0,0,0,0.1) | Card piccola |
| G Negative Elevation M | blur 15, spread -3, y 10 | Card media |
| G Negative Elevation L | blur 50, spread -15, y 25 | Card grande |
| G Primary Elevation S | blur 8, spread 1, radius 3 | Card su dark |

Tutti: Background `#ffffff`, bordo `#f5f8f9`, padding 20.

### Strutturali
| Stile | Nota |
|---|---|
| G Negative Bordered | bianco, bordo `#c3cfd5` solid, radius 10, padding 20 |
| G Popup-Header | bordo bottom `#c3cfd5`, padding 20 |
| Section-Header | bordo bottom, padding bottom 20 |
| Page Margins | padding H 20px (5px su mobile) |
| G Secondary 4 Section Background | bg Secondary 4, bordi top/bottom, padding V 10 |
| G RG Row | trasparente, padding H 10, hover → bg Secondary 4 |
| RG Row Secondary 3.5 | bg Secondary 4, bordo `#c3cfd5`, radius 10, padding 6/10 |
| Filter Tab | bg Secondary 4, bordo `#c3cfd5`, radius 10, hover → bordo più scuro |
| G BTN Background | bg `cmvoo` (grigio hover), radius 20, padding 7/14 |

---

## 7. Popup & Focus Groups

### Standard Popup
```
Border radius: 6px · Shadow: nessuno
```

### FG Standard Fancy / Fancy Padding
```
Background: bianco (OB006)
Border: Secondary 3 solid, radius 10
Shadow: blur 50, spread -15, rgba(0,0,0,0.3)
Padding: nessuno / 10px
```

### FG Primary Transparent
```
Background: dark overlay (cnDfn)
Border radius: 10
Shadow: blur 50, spread -15
Padding: 4/6
```

---

## 8. Altri elementi

### Page Background
```
Background: var(--color_OB006_default) — grigio/bianco chiaro
```

### Table Standard
```
Background: bgcolor · Bordo: secondary solid · Radius: 10
Shadow: blur 25, spread -15 · Separatori verticali: nessuno
```

### RG Standard Fancy
```
Separator: nessuno
```

### Link Color
```
Font: Inter 500, 12px, #99deff (Color Tertiary)
Hover: testo Color Main + underline
```

### Navigation Tab Background
```
bg trasparente · bordo bottom Secondary 3
```

### Navigation Tab Option
```
bg nessuno · bordo bottom animato (indicatore attivo) · radius top 10 · padding 7/15
```

---

## 9. Icone

| Stile | Colore |
|---|---|
| II Primary (IonicIcon) | `#070808` |
| II Secondary 2 (IonicIcon) | `#788287` |
| I Secondary 2 (Icon) | `#788287` |

---

## 10. Convenzioni responsive

- **Breakpoint tablet**: font heading -8/10px
- **Breakpoint mobile**: font -2/4px, padding pulsanti ridotti (10px H), icon -2px
- **Page Margins**: 20px → 5px su mobile

---

## 11. Naming conventions stili

| Pattern | Significato |
|---|---|
| `BTN Primary/Secondary/Transparent` | Gerarchia visiva principale |
| `BTN Color Main/Secondary` | Variant con accent blu |
| `BTN Alert` | Variant distruttiva |
| `BTN Icon` | Solo icona |
| `BTN Vertical` | Icon above text |
| `BTN Navigation / Tab Navigation` | Navigazione strutturale |
| `G Negative` | Container bianco |
| `G Primary` | Container nero |
| `G Color Main/Secondary/Tertiary` | Container colorato |
| `G *Elevation S/M/L` | Profondità con shadow |
| `H1–H8` | Gerarchia heading |
| `Body L/M/S/XS` | Scale testo body |
| `Caption` | Testo piccolo enfatizzato |
| `INP/DD/MINP/SB/MDD/DTP/FU/PU` | Form elements |

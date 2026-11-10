# Proteomics Lab Tools — TMT Calculator

**Platform:** Proteomics Lab Tools  
**Application:** TMT Calculator  
**Companion platform:** [SILAMBU](https://kathiralagesan.github.io/silambu/)  
**Created by Kathirvel Alagesan**.

A responsive, browser-based TMT10-plex labeling recipe calculator.

Enter the dried-peptide amount, desired peptide concentration, TMT stock strength, solvent composition and quenching conditions. The page immediately calculates the buffer, TMT, additional acetonitrile and hydroxylamine volumes per labeling channel. The calculator runs entirely in the browser, with no backend, login or data upload.

## Open locally

Download `index.html` and open it in a modern browser. Calculations work without an internet connection. The **Oswald** and **Inter** web fonts are loaded from Google Fonts when a connection is available; offline, the layout uses system fallbacks.

## Publish on GitHub Pages

1. Create a GitHub repository, for example `tmt-calculator`.
2. Upload `index.html` to the root of the repository (you can also upload this `README.md`).
3. Navigate to **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
4. Choose **main** and **/(root)**, then save.
5. Once GitHub Pages finishes deploying, visit `https://YOUR-USERNAME.github.io/tmt-calculator/`.

No build process, JavaScript dependencies or frameworks are required.

## Editable parameters

- Dried peptide amount (µg)
- Desired peptide concentration in the labeling reaction (µg/µL)
- TMT stock concentration, switchable between µg/µL and mM
- Target TMT concentration in the labeling reaction (mM)
- Target acetonitrile fraction (% v/v)
- Hydroxylamine stock and final quench concentrations (% v/v)
- TMT vial mass, stock-reconstitution ACN volume and conversion factor
- ACN fraction in the stock, buffer identity/concentration/pH, labeling/quench times

The copy-protocol, print, reset and stock-reconstitution tools are included. Browser storage keeps entered values locally when permitted.

## Default scenario

| Variable | Default |
|---|---:|
| Dried peptides | 10 µg |
| Desired peptide concentration | 1 µg/µL |
| TMT vial | 0.8 mg |
| Reconstitution ACN | 41 µL |
| TMT stock | 19.51 µg/µL (≈56.99 mM) |
| Target TMT | 13 mM |
| Target ACN | 45% v/v |
| TEAB added | 5.50 µL |
| TMT stock added | 2.28 µL |
| Additional ACN | 2.22 µL |
| Total labeling mix | 10.00 µL |
| 5% hydroxylamine quench | 1.11 µL |

Quenching gives approximately 0.5% final hydroxylamine **after** the addition.

## Calculations

Given peptide mass `M` (µg), desired concentration `Cp` (µg/µL), TMT stock concentration `Cs` (mM), target TMT concentration `Ct` (mM), ACN fraction `f` and TMT-stock ACN fraction `fs`:

- `Vreaction = M / Cp`
- `VTMT = Vreaction × Ct / Cs`
- `VACN = Vreaction × f − VTMT × fs`
- `Vbuffer = Vreaction − VTMT − VACN`
- `Vquench = Vreaction × Ch_final / (Ch_stock − Ch_final)`

Use concentrations as fractions (e.g. 45% = 0.45) where applicable. TMT10 mass-concentration conversion uses molecular weight 342.4 g/mol as the default; change the conversion factor for another reagent.

## Scientific notes

This is a **reagent-volume planning tool**, not a guarantee of labeling efficiency. Starting protein input may differ from the recovered peptide mass. Check labeling efficiency, sample pH, digestion reagents, and compatible solvents. The reference panel in the HTML page identifies the distinct Opt-TMT-style and Zecha et al. labeling conditions; the defaults should not be presented as a single exact reproduction of both studies.

## Design

Compact, flat color-block layout using the palette `#E9DFCF`, `#242726`, `#5A635C`, `#A44B37`, `#C6A267` and `#535A7A`. **Oswald** headings and **Inter** body text, with font fallbacks. Inspired by the design language of [SILAMBU](https://kathiralagesan.github.io/silambu/) without reproducing its page layout.

Created by **Kathirvel Alagesan**.

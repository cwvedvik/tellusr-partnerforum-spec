# TellusR Partnerforum — Teknisk & redaksjonell spesifikasjon

Interaktivt HTML-slidedekk fra **Coupler AS** for ledelsen i **TellusR AS**: et self-hostet
Discourse-community med TellusR-søk som motor.

**Live:** https://cwvedvik.github.io/tellusr-partnerforum-spec/

## Navigasjon

| Tast | Handling |
|------|----------|
| `←` `→` / `space` | Forrige / neste (stegvis avsløring på diagram-slides) |
| `Esc` | Oversikt over alle slides |
| `N` | Notater |

Klikk på `Connector`-noden på arkitektur-slidet for utdypende detaljer.

## Eksport til PDF

Åpne i Chrome → Skriv ut → «Lagre som PDF» (én slide per side, liggende).

## Teknisk

Én selvstendig `index.html` — innebygd SVG, CSS og JS. Eneste eksterne avhengighet er
Google Fonts (Raleway + JetBrains Mono). Bygget etter Coupler sin merkevareprofil.

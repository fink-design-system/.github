<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fink-design-system/.github/main/profile/assets/banner-dark.svg">
  <img alt="Fink Design System: barrierefreie Komponenten auf KoliBri" src="https://raw.githubusercontent.com/fink-design-system/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://www.npmjs.com/package/@fink-ui/react"><img alt="npm" src="https://img.shields.io/npm/v/@fink-ui/react?style=flat-square&label=npm&color=3b2fc9"></a>
  <a href="https://fink-design-system.github.io"><img alt="Website" src="https://img.shields.io/badge/Website-fink--design--system.github.io-3b2fc9?style=flat-square"></a>
  <a href="https://public-ui.github.io"><img alt="Basis: KoliBri 5" src="https://img.shields.io/badge/Basis-KoliBri%205-2a1f9e?style=flat-square"></a>
  <img alt="WCAG 2.2 AA" src="https://img.shields.io/badge/WCAG-2.2%20AA-2a1f9e?style=flat-square">
  <img alt="BITV 2.0 / EN 301 549" src="https://img.shields.io/badge/BITV%202.0-EN%20301%20549-2a1f9e?style=flat-square">
  <img alt="Lizenz EUPL-1.2" src="https://img.shields.io/badge/Lizenz-EUPL--1.2-2a1f9e?style=flat-square">
</p>

Fink ist ein Design System für Web-Anwendungen, die barrierefrei sein müssen. Es baut auf
[KoliBri](https://public-ui.github.io) (Public UI) auf und erfindet Barrierefreiheit nicht neu: Was KoliBri kann, nutzt
Fink. Eigene Komponenten entstehen nur dort, wo KoliBri eine Lücke hat, und sie bestehen selbst wieder aus
KoliBri-Bausteinen.

```html
<fink-input-email _label="E-Mail-Adresse"></fink-input-email>
<fink-button _label="Antrag absenden" _variant="primary"></fink-button>
```

## Was drin ist

- **Ein Präfix.** Jedes Element heißt `fink-*`, auch die von KoliBri. In React, Vue und Angular heißen alle
  Komponenten `Fink*`.
- **47 eigene Komponenten**, etwa Stepper, Aufgabenliste, Datei-Upload, Tag-Eingabe, Consent-Banner, Tour und
  Transfer-Liste.
- **Ein Paket je Framework:** `@fink-ui/react`, `@fink-ui/vue`, `@fink-ui/angular` oder `@fink-ui/components` für HTML ohne
  Framework. KoliBri und das Theme kommen mit, dazu genau ein Stylesheet, `fink.css`.
- **Ein Theme für alles.** KoliBri und die eigenen Komponenten teilen dieselben Design Tokens. Ein eigenes Theme leitet
  sich mit `defineFinkTheme({ extends })` von einem vorhandenen ab und ändert nur, was abweicht.
- **Hell und dunkel.** Jede Farbe hat einen Wert für beide Schemata, die Seite folgt dem System oder einer gespeicherten
  Wahl.

## Barrierefreiheit wird geprüft

Die Doku-Website ist zugleich der größte Integrationstest. Jeder Durchlauf prüft sie mit axe-core gegen WCAG 2.2 AA,
EN 301 549 und BITV 2.0: alle Seiten auf Deutsch und Englisch, hell und dunkel, bei 320 px Breite, mit vergrößerten
Textabständen und in den Zuständen der Komponenten. Beim Umstieg auf KoliBri 5 waren das 2.727 Prüfungen, alle
bestanden. Was an KoliBri selbst auffällt, melden wir an [public-ui/kolibri](https://github.com/public-ui/kolibri).

## Warum KoliBri als Basis

Jede Verbesserung in KoliBri erreicht alle Fink-Anwendungen, ohne dass jemand dafür etwas tun muss. In einer eigenen
Messung lud dieselbe Seite (KoliBri-Kern, Default-Theme, eine Komponente) mit KoliBri 4.5.0 1.941 KB gzip, mit
4.7.0-rc.1 noch 160 KB.

## Loslegen

```bash
pnpm add @fink-ui/react
```

```tsx
import '@fink-ui/react/fink.css';
import { defineCustomElements, FinkButton } from '@fink-ui/react';

await defineCustomElements();
```

Die Pakete liegen auf npm: [`@fink-ui/components`](https://www.npmjs.com/package/@fink-ui/components),
[`@fink-ui/react`](https://www.npmjs.com/package/@fink-ui/react), [`@fink-ui/vue`](https://www.npmjs.com/package/@fink-ui/vue) und
[`@fink-ui/angular`](https://www.npmjs.com/package/@fink-ui/angular), aktuell in Version 0.1.0. Katalog,
Theming, Patterns und Beispiele stehen auf **[fink-design-system.github.io](https://fink-design-system.github.io)**,
der Quellcode der Website im Repository
[fink-design-system.github.io](https://github.com/fink-design-system/fink-design-system.github.io).

Fink steht unter der [EUPL-1.2](https://github.com/fink-design-system/fink-design-system.github.io/blob/develop/LICENSE).

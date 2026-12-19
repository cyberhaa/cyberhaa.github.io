# Unser Zuhause Haus

Deutschsprachiger Smart-Home-Blog unter [www.unserzuhausehaus.de](https://www.unserzuhausehaus.de) – gebaut mit [Hugo](https://gohugo.io/) (Extended) und dem Theme [Blowfish](https://blowfish.page/). Gehostet wird die Seite kostenlos über **GitHub Pages** mit automatischem Deployment per GitHub Actions.

## Tech-Stack

- **Static Site Generator:** Hugo Extended v0.172.3
- **Theme:** Blowfish v3.13.0 als Git-Submodule unter `themes/blowfish`
- **Hosting:** GitHub Pages mit Custom Domain (`static/CNAME`)
- **CI/CD:** `.github/workflows/pages-deploy.yml` – buildet bei jedem Push auf `main` und deployt via `actions/deploy-pages`
- **Sprache:** Deutsch (`de-DE`)

## Projektstruktur

```text
.
├── config/_default/
│   ├── hugo.toml           # Basis-Konfiguration, Permalinks, Sitemap, Related-Posts
│   ├── params.toml         # Theme-Einstellungen (Design, Homepage, Artikel, SEO)
│   ├── languages.de.toml   # Sprache, Autorin, Beschreibung
│   ├── menus.de.toml       # Haupt- und Footer-Menü
│   └── markup.toml         # Goldmark/Highlighting-Einstellungen
├── content/
│   ├── _index.md           # Startseite (Profil + letzte Artikel)
│   ├── posts/              # Artikel als Page Bundles (index.md + Bilder)
│   └── about|datenschutz|impressum/index.md
├── layouts/
│   ├── partials/schema.html    # JSON-LD (WebSite, BlogPosting, Breadcrumbs, FAQPage)
│   ├── partials/footer.html    # Footer mit Affiliate-Hinweis & CC-BY-4.0
│   └── shortcodes/faq.html     # FAQ-Akkordeon aus Front-Matter
├── assets/img/             # Avatar, Default-OG-Bild
├── static/                 # Favicons, CNAME, Kontakt-SVG
├── data/amazon.yaml        # Archiv der Amazon-Kurzlinks (Referenz)
└── themes/blowfish/        # Theme als Submodule
```

## Lokale Entwicklung

Voraussetzungen: **Hugo Extended ≥ 0.169** (getestet mit 0.172.3) und Git.

```bash
# Repo inkl. Theme-Submodule klonen
git clone --recurse-submodules https://github.com/cyberhaa/cyberhaa.github.io.git
cd cyberhaa.github.io

# Falls das Repo schon ohne Submodule geklont wurde
git submodule update --init --recursive

# Vorschau mit Live-Reload
hugo server

# Produktionsbuild
hugo --gc --minify
```

Die fertige Seite landet in `public/` (nicht eingecheckt).

## Artikel anlegen

Neue Artikel sind **Page Bundles**, damit Bilder direkt beim Artikel liegen und die URL stabil bleibt:

```text
content/posts/mein-neuer-artikel/
├── index.md
└── featured.jpg        # wird automatisch als Hero-/OG-Bild erkannt
```

Front Matter Beispiel:

```yaml
---
title: "Vollständiger Titel mit Hauptkeyword"
seoTitle: "Kurzer SEO-Titel (ca. 40 Zeichen)"
date: 2026-12-19
lastmod: 2026-12-19
description: "Meta-Description mit 140–155 Zeichen inklusive Hauptkeyword."
summary: "Gleicher Text wie description."
categories:
  - Smart Home
tags:
  - Home Assistant
  - Zigbee
alt: "Aussagekräftiger Alt-Text für das Featured Image"
featureimagecaption: "Bildunterschrift unter dem Hero-Bild"
showTableOfContents: true
faq:                      # optional – wird als Akkordeon + FAQPage-Schema ausgegeben
  - q: "Frage?"
    a: "Kurze, hilfreiche Antwort."
---
```

- `seoTitle` wird mit dem Site-Namen ergänzt (`… · Unser Zuhause Haus`), deshalb kurz halten.
- Im Text `## Häufige Fragen` gefolgt von `{{< faq >}}` einfügen, um die FAQ anzuzeigen.
- Interne Links als relative Pfade schreiben: `[Titel](/posts/anderer-artikel/)`.
- Bilder im selben Ordner ablegen und relativ verlinken: `![Alt-Text](bild.jpg)`.

## Regeln für Inhalte & Affiliate

- Sprache: Deutsch, Du-Ansprache, praxisnah und persönlich.
- Jeder Affiliate-Link wird mit `*` markiert, z. B. `[Sonoff Zigbee-Stick *](https://amzn.to/…)`.
- Amazon-Kurzlinks werden direkt im Artikel gepflegt; `data/amazon.yaml` dient nur noch als Referenz.
- Kategorien: `Smart Home`, `Server und Netzwerk`, `3D-Druck`.
- Tags bestehen bleiben konsistent (z. B. `Home Assistant`, `Zigbee`, `Unraid`, `Neptune 4`).
- Kein Kommentarsystem, keine externen Tracking-Skripte.

## SEO-Features

- Canonical-URLs, OpenGraph/Twitter Cards inkl. Default-OG-Bild (`assets/img/og-default.jpg`)
- `sitemap.xml` ohne dünne Tag-/Kategorie-Seiten (`excludedKinds`)
- JSON-LD: `WebSite`, `BlogPosting` (mit Bild, Publisher und Autorin), `BreadcrumbList` und `FAQPage`
- `robots.txt` mit Sitemap-Verweis
- Last-Modified stammt aus dem Front Matter (`lastmod`) bzw. dem Git-Commit

## Deployment

Ein Push auf `main` startet den Workflow `.github/workflows/pages-deploy.yml`:

1. Checkout inklusive Theme-Submodule
2. Hugo Extended 0.172.3 installieren
3. `hugo --gc --minify --baseURL …` bauen
4. Artefakt hochladen und auf GitHub Pages deployen

In den GitHub-Repo-Einstellungen muss unter **Pages → Build and deployment** die Source auf **GitHub Actions** stehen und die Custom Domain `www.unserzuhausehaus.de` hinterlegt sein.

## Lizenzen

- Code/Theme: MIT (siehe `LICENSE`, Blowfish unter `themes/blowfish/LICENSE`)
- Artikelinhalte: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de), sofern nicht anders angegeben

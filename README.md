# Klantsite De Vlerk Amphitours (herbouw)

Standaard-one-pager van BBs Site-basis, herbouwd met de content van de amfibie-site en het amfibie-palet in de design tokens. Class-namen, tokens en structuur volgen de basis één-op-één, dus de cijfertabellen in NOVAMIRA.md gelden onverkort.

## Structuur

- index.html: hero, uitjes (services), reviews, over (about), veelgestelde vragen (faq), contact
- css/style.css: alle styling; alleen het kleurblok in :root is op het amfibie-palet gezet
- privacy/index.html: privacypagina met placeholderblokken
- 404.html, robots.txt, llm.txt, favicon.svg (amfibie-icoon), .pages.yml.example, sitemap.xml.example, _headers, _redirects.example
- AGENTS.md: code-standaard (bron van waarheid voor AI-tools); NOVAMIRA.md: conversieregels naar WordPress/CrocoBuilder

## Nog te doen

1. og-image 1200×630, favicon.ico en apple-touch-icon aanvullen (binaire bestanden, niet via de API).
2. Overige reviewcitaten aanleveren (nu placeholders).
3. Prijsinformatie aanvullen (nu placeholder in FAQ en JSON-LD).
4. btw-id in de footer aanleveren.
5. Privacyteksten laten opstellen en juridisch laten controleren.
6. Bij go-live: sitemap.xml activeren, Sitemap-regel in robots.txt, domeinkoppeling via Cloudflare Pages.

## Werken aan deze repo

Eén klus = één branch; PR naar main. De PR-controle staat in .github/workflows/pr-validatie.yml. Code-standaard: AGENTS.md in de repo-root.

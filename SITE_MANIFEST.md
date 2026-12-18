# LEGION Website — Site Manifest & Architecture Documentation

> **Version**: 1.9.0  
> **Projekt**: LEGION (machine LEarninG-enabled Identification of archaeological Objects in the middle daNube river basin)  
> **Repository**: [legion-hsa-2-0.github.io](https://github.com/LEGION-HSA-2-0/legion-hsa-2-0.github.io)  
> **Zweck dieser Dokumentation**: Vollständiges Manifest zur Gestaltung, dem technischen Aufbau, den visuellen Tokens, den interaktiven Funktionen, den Systemgrenzen und einer schrittweisen Bauanleitung zur exakten Reproduktion der Website (z. B. in Kimi, ChatGPT oder Claude).

---

## 1. Übersicht & Systemarchitektur

Die LEGION-Website ist eine **moderne, hochperformante statische Webanwendung**, die ohne Build-Tools (wie Webpack, Vite oder React) auskommt. Sie setzt auf native Webstandards und CDN-eingebundene Libraries.

### Tech Stack
* **HTML5**: Semantisches Markup, Schema.org Structured Data (`ResearchProject`, `Dataset`, `ScholarlyArticle`, `WebSite`), Open Graph / Twitter Card Meta-Tags, WCAG 2.1 AA konforme Zugänglichkeit mit vollen `aria-*`-Labels und Tastaturfokus.
* **Vanilla CSS3**: Eigenes Design-System mit CSS Custom Properties (Variables), Flexbox, CSS Grid, Glassmorphic Layering, CSS-Masking (`mask-image`), `:focus-visible`-Outlines und optimiertes LCP-Poster-Rendering.
* **Vanilla JavaScript (ES6+)**: Keine Frameworks. Leichtgewichtiges Skript (`main.js`) für on-demand LERP-Animationen (energieeffizient pausierend), Scroll-Sync, 3D-Kamerasteuerung, Scroll-Spy und Mini-Scrollbars.
* **Google `<model-viewer>` (v4.4.0)**: Fest gepinnte Web Component für interaktives 3D-Rendering von GLB-Modellen inklusive AR-Unterstützung und nativer Poster-LCP-Optimierung via CDN.
* **Leaflet JS (v1.9.4)**: Für die interaktive GIS-Karte (`carnuntum-map.html`, aktuell interner Entwurf / noindex).
* **Lokale Web Fonts (Self-Hosted WOFF2, DSGVO-konform)**: *Zilla Slab* (Serif für Headlines, Schnitte 400/600/700) & *Inter* (Variable Sans-Serif für Fließtext, Schnitte 300–700) lokal unter `assets/fonts/` eingebunden mit `font-display: swap` und `font-size-adjust: from-font`.
* **Automatisierung**: GitHub Actions (`daily-monitor.yml`) für tägliche automatische Verfügbarkeits- und Integritätsprüfungen sowie Suchmaschinen-Updates (IndexNow).
* **Hosting**: GitHub Pages (Static Site Hosting).

### Ordner- & Dateistruktur
```
legion-hsa-2-0.github.io/
├── .github/workflows/          # CI/CD & Automatisierung (daily-monitor.yml)
├── index.html                  # Hauptseite (Landing Page, News, Team, 3D-Viewer, Partner)
├── carnuntum-map.html          # Interaktive GIS-Karte (Draft / unlisted / noindex)
├── legal.html                  # Impressum & Datenschutz (Legal Notice)
├── style.css                   # Zentrales Stylesheet (Design System, Layout, Komponenten v1.9.0)
├── main.js                     # Hauptinteraktionsskript (on-demand 3D-Lerp, Scroll-Spy, Lightbox, v1.8.9)
├── robots.txt & sitemap.xml    # SEO & Indexierungs-Vorgaben
├── scripts/daily_interact.py   # Daily Monitor, Health Check & IndexNow-Ping
├── README.md                   # Repository-Überblick
├── SITE_MANIFEST.md            # Diese Architektur- & Design-Dokumentation
└── assets/                     # Medien, lokale Schriften & 3D-Modelle
    ├── fonts/                  # Lokal gehostete WOFF2-Schriftarten (Inter v20 & Zilla Slab v12)
    ├── logo.webp               # LEGION Branding Logo
    ├── jug1k.glb               # 3D-Modell Krug (Hero Section)
    ├── folded_beaker1k.glb     # 3D-Modell Faltenbecher (Challenge Section)
    ├── incense_bowl1k.glb      # 3D-Modell Räucherschale (Challenge Section)
    ├── pot1k.glb               # 3D-Modell Topf (Challenge Section)
    ├── hero-jug.webp           # 3D-Poster Fallback Image
    ├── award_visart_eccv_2026_certificate.webp # WebP-Vorschau des Best-Paper-Award-Zertifikats
    ├── 2026_VISART_ECCV_Best_Paper_Award_Certificate.pdf # Original-PDF des Best-Paper-Award-Zertifikats
    └── news_*.webp             # News- & Methodik-Bilder
```

---

## 2. Design System & Visuelle Tokens

Das visuelle Erscheinungsbild ist ein **futuristischer Dark Mode mit archäologischem Bezug** (Terracotta-Töne kombiniert mit modernem Cyan & Navy).

### CSS Custom Properties (`style.css`)
```css
:root {
    /* Marken-Farbpalette */
    --bg-dark: #0a0a0a;             /* Haupt-Hintergrund */
    --navy: #1A2B3C;                /* Dunkler Kontrast / Karten-Details */
    --terracotta: #D46A43;          /* Primäre Akzentfarbe (vom Keramik-Logo) */
    --cyan: #00B5CC;                /* Sekundäre Akzentfarbe (Tech / AI-Aspekt) */
    --brand-bridge: #6A8F87;        /* Überbrückungsfarbe (Brücke zwischen Erdtönen & Tech) */
    
    /* Verläufe & Glow-Effekte */
    --brand-gradient: linear-gradient(135deg, var(--terracotta) 0%, var(--cyan) 100%);
    --brand-glow: rgba(212, 106, 67, 0.4);
    --terracotta-glow: rgba(212, 106, 67, 0.5);
    --brand-bridge-glow: rgba(106, 143, 135, 0.5);
    --cyan-glow: rgba(0, 181, 204, 0.5);
    
    /* Text & Oberflächen */
    --text-main: #f0f0f0;           /* Primärer Hellgrau-Text */
    --text-dim: #a0a0a0;            /* Gedämpfter Sekundärtext */
    --card-bg: rgba(255, 255, 255, 0.03); /* Glassmorphism Kartenhintergrund */
    
    /* Animationen */
    --transition-smooth: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}
```

### Typografie
* **Überschriften (`h1`, `h2`, `h3`, `h4`)**: `'Zilla Slab', serif; font-weight: 600/700;`
  * Verleiht der Seite einen wissenschaftlich-eleganten Buchdruck- & Epigraphik-Charakter.
* **Fließtext & UI-Elemente**: `'Inter', sans-serif; font-weight: 300/400/500/600;`
  * Maximale Lesbarkeit für Daten, Listen und Navigation.

### Visuelle Stilmittel & Effekte
* **Glassmorphism**: Karten nutzen `background: var(--card-bg)`, dezente Ränder (`border: 1px solid rgba(255, 255, 255, 0.05)`) und teils `backdrop-filter: blur()`.
* **Farbcodierte Unterränder**: News- und Challenge-Karten besitzen Akzent-Bordüren an der Unterseite (`border-bottom: 4px solid var(--terracotta)` etc.).
* **Hintergrund-Blobs**: Weiche, animierte Farbverläufe im Hintergrund (`.gradient-blob`), die Tiefe erzeugen.

---

## 3. Seiten- & Komponenten-Breakdown

Die Hauptseite (`index.html`) gliedert sich in folgende logische Abschnitte:

### A. Navigation (`<nav>` & `.side-nav`)
* **Top Navigation (`#navbar`)**:
  * Fixiert am oberen Bildschirmrand.
  * Wechselt beim Scrollen (>50px) dynamisch den Hintergrund zu einem abgedunkelten Glasseffekt (`.scrolled`).
  * Hamburger-Button (`.mobile-menu-btn`) öffnet mobiles Fullscreen-Menü (`.mobile-nav`).
* **Side-Dot Navigation (`.side-nav`)**:
  * Vertikal zentrierte Punktnavigation am rechten Bildschirmrand.
  * Zeigt bei Hover den Namen des Abschnitts als Tooltip an (`data-label`).
  * Werden via Scroll-Spy automatisch als `.active` markiert.

### B. Hero Section (`#hero`)
* **Links**: Tagline ("HERITAGE SCIENCE AUSTRIA 2.0") mit verlinkter Gold-Badge (`🏆 Best Paper Award · VISART VIII @ ECCV 2026` → `#best-paper-award`), Titel ("LEGION"), Untertitel, Kurzbeschreibung & CTA-Button ("EXPLORE PROJECT").
* **Rechts**: Interaktiver 3D Model Viewer (`<model-viewer src="assets/jug1k.glb">`).
  * **Ladeanzeige**: Eigener Ladebalken (`.model-loader-container`), der den Asynchron-Ladefortschritt in % anzeigt.
  * **Scroll-Sync**: Dreht sich sanft bei Scrollen der Seite.
* **Unten**: Animierter Scroll-Indikator (Maus-Symbol).

### C. News Section (`#news`)
* Raster-Grid (`.grid`) aus 26 News-Karten. Ganz links angeheftet: Die farblich dominante **Best Paper Award (VISART @ ECCV 2026)** Highlight-Karte mit leuchtendem Gold/Bernstein-Farbthema (`.card-featured-award`), gefolgt von der bisher angehefteten Karte zum **CENTURIA Dataset & Paper Release**, dem Beitrag zum **Conference Lab: Artificial Pasts 2026** (12. Dezember 2026, inkl. Veranstaltungsplakat als WebP & PDF), dem Beitrag zu **CENTURIA Preprint on Hugging Face Papers** (12. Dezember 2026), dem Beitrag zu **LEGION at CHNT31: AI under Real-World Conditions** (12. November 2026), dem **HEAS-Blogbeitrag** *„Reading All the Lines of Archaeological Legacy Records“* (2. November 2026), dem Feature-Beitrag des **Allen Institute for AI (Ai2)** zu **olmOCR 2 & LEGION** (28. Oktober 2026), der Ankündigung zur Konferenz **Heritage Meets Science 2** (23. Oktober 2026, verlinkt mit offiziellem HSA-Beitrag auf heritagescience.at) und den nachfolgenden Karten in zyklischer Farbpalette (`terracotta` → `brand-bridge` → `cyan`).
* Jede Karte enthält:
  * 16:9 Vorschaubild mit Hover-Tooltip für Bildrechte (`.photocredit-tooltip` mit `max-width`, Ellipsis & Overflow-Schutz).
  * Datum / Tag, Überschrift mit einheitlicher Mindesthöhe, verlinkten Text und Buttons.
  * **Custom JavaScript Mini-Scrollbars (`.card-scrollbar-track` & `.card-scrollbar-thumb`)**: Einheitliche 36px-Schieber in Kachel-Akzentfarbe mit dynamischer CSS-Maske (`mask-image`), die bei Überlauf sanft einblenden und interaktives Drag-to-Scroll sowie Klick-Sprünge unterstützen.

### D. Challenge / About Section (`#about`)
* Vorstellen des archäologischen Problems (Data Overload & Manual Bottleneck).
* 3 Karten mit integrierten 3D Model Viewern (`folded_beaker1k.glb`, `incense_bowl1k.glb`, `pot1k.glb`), jeweils mit eigener Markenfarbe akzentuiert.

### E. Methodology & Impact Sections (`#methodology`, `#impact`)
* Visualisierung der Semi-supervised Computer Vision Pipeline, Human-in-the-Loop (HITL), Open Source Tools & typochronologischen Auswertungen.

### F. Open Science, Data & Publications Section (`#opensource`)
* **Best Paper Award Showcase (`#best-paper-award`)**: Vollbreites Gold-Banner ganz oben im Kapitel mit interaktiver WebP-Vorschau des **VISART VIII @ ECCV 2026 Best Paper Award** Zertifikats, Lightbox-Vollansicht (`#certificateModal`), direktem PDF-Download (`assets/2026_VISART_ECCV_Best_Paper_Award_Certificate.pdf`), „Copy Direct Link“ (`#best-paper-award`) sowie DOI- & Workshop-Links.
* **Featured Dataset Showcase**: CENTURIA Benchmark Dataset (507 Datensätze — 57 Train / 450 Test, CC BY 4.0) auf **Zenodo** (`10.5281/zenodo.24145080`), öffentliches Evaluations- & LoRA-Fine-Tuning-Repository auf **GitHub** (`LEGION-HSA-2-0/CENTURIA`), feinabgestimmte LoRA-Checkpoints auf Zenodo (`10.5281/zenodo.24145610`) sowie ausklappbarer Zenodo-BibTeX-Zitierblock.
* **Featured Publication Showcase**: Erste Projektpublikation (*"OCR-Based Field Extraction for Archaeological Pottery Metadata: The CENTURIA Dataset"*, arXiv:2608.30616 / WiCV & VISART VIII @ ECCV 2026) mit verlinktem Best-Paper-Award-Badge (`#best-paper-award`), Zertifikat-PDF-Button, DOI, arXiv, PDF-Download und interaktivem BibTeX-Zitierblock.
* **GitHub Organization Banner**: Prominenter Banner mit Direktlinks zur Organisation [`LEGION-HSA-2-0`](https://github.com/LEGION-HSA-2-0), Badges und Einladung zur wissenschaftlichen Open-Source-Zusammenarbeit.

### G. Team Section (`#contact`)
* Linke Spalte mit Projektbeschreibung, institutionellen Projektseiten-Links (`@OeAI` & `@CVL`) sowie einem darunter platzierten **Student Callout Banner** (`.student-callout-banner` mit Cyan-Akzent), das Studierende der Computer Vision und Archäologie zur Mitarbeit (Volunteering, Praktika, Projektmitarbeit) einlädt und bündig mit den Team-Karten abschließt.
* Rechte Spalte mit zwei institutionellen Team-Karten:
  1. **OeAI Team** (Austrian Archaeological Institute / OeAW)
  2. **CVL Team** (Computer Vision Lab / TU Wien)
* Enthält Einzelprofile mit SVG-Icons für **ORCID**, persönliche/institutionelle Websites und **LinkedIn**.

### H. Partners Section (`#partners`)
* Auto-fit Grid mit 7 Partner-Logos (OeAI, CVL, ACDH-CH, LSNÖ, Carnuntum, Wien Museum, UWK).

### I. Footer (`<footer>`)
* **Funding Card**: Angaben zum Förderprogramm *Heritage Science Austria 2.0* inkl. offiziellem **ÖAW-Logo** (OeAW, Grant `Heritage_2024-12_LEGION`, 2026–2028).
* **Initiative Card**: Eigenständige Kachel zur **Heritage Science Austria** Initiative (interdisziplinäres Netzwerk, Erforschung & Bewahrung materiellen Kulturerbes, E-RIHS-Anbindung, offizielles HSA-Logo und Link zu `heritagescience.at`).
* **Sketchfab 3D Asset Credit**: Attribution für bereitgestellte 3D-Scans (LSNÖ, CC BY-NC).
* **Lizenz-Shields**: CC BY 4.0 (Inhalte) & MIT License (Code).
* **Antigravity Badge**: "Vibecoded using Google Antigravity (Gemini 3.7 Flash)".

---

## 4. Interaktive Fähigkeiten & JS-Logik (`main.js`)

| Funktion | Mechanismus | Beschreibung |
| :--- | :--- | :--- |
| **3D Scroll Camera Orbit** | `requestAnimationFrame` + LERP (`0.05`) | Synchronisiert die Drehung des Hero-3D-Modells (`cameraOrbit`) mit der Scroll-Position. Pausiert 3s lang, wenn der Nutzer das Modell manuell dreht. |
| **3D Model Loader** | `viewer.addEventListener('progress')` | Berechnet den Ladefortschritt und aktualisiert die `.model-loader-fill`-Breite sowie Prozentanzeige, bevor das Modell eingeblendet wird. |
| **Scroll Reveal** | `revealOnScroll()` | Überprüft `getBoundingClientRect().top` und fügt `.active` zu `.reveal`-Elementen hinzu, wenn sie ins Sichtfeld rollen. |
| **Scroll Spy** | `scrollSpy()` | Berechnet die aktiven Sektionen und setzt die Klasse `.active` auf die Header-Links und Side-Dots. |
| **News Scroll Fade Masking** | `updateNewsScrollFades()` | Prüft `scrollTop` und `clientHeight` von `.news-text-scrollable`. Erzeugt dynamische `linear-gradient` Transparenzen oben/unten. |
| **Custom Card Mini-Scrollbars** | `initCardMiniScrollbars()` | Berechnet exakt einheitliche 36px Scroll-Thumbs in Kachel-Akzentfarben mit 1:1 Drag-Synchronisation und Track-Klick. |
| **News Detail Modal / Lightbox** | `openNewsModal()` / `closeNewsModal()` | Öffnet ein zentriertes `<dialog>`-Modal mit vollständigem Text, großem Bild, Fotocredit, Links und Farbakzent beim Klick auf den Vergrößerungs-Button oder das Kartenbild. Pausiert den Autoplay-Slider und sperrt Body-Scroll. |
| **Certificate Lightbox & Deep-Links** | `openCertificateModal()` / `closeTopLayer()` / `revealHashTarget()` | Öffnet das `<dialog closedby="any">` Zertifikats-Modal (`#certificateModal`) mit `@starting-style`-Top-Layer-Animation und Safari-Fallback, behandelt verschachtelte Anker-Scrolls (`#best-paper-award`) inklusive sofortigem `.reveal`-Activation bei Direktaufruf und kopiert Share-URLs per Clipboard-API. |
| **Mobile Drawer Toggle** | Event-Listener auf `.mobile-menu-btn` | Schaltet die Klasse `.active` der mobilen Navigation um und wechselt das Icon zwischen ☰ und ✕. |

---

## 5. Grenzen & Einschränkungen (What it CAN & CANNOT do)

### Was die Website KANN:
✅ Interaktive 3D-Modelle ohne Plugins im Browser darstellen (WebGL).  
✅ Vollständig responsiv auf Smartphones, Tablets und Widescreen-Monitoren agieren.  
✅ Äußerst schnelle Ladezeiten erzielen (da kein JavaScript-Framework gebündelt werden muss).  
✅ SEO-Ergebnisse maximieren durch strukturierte JSON-LD Schema.org Metadaten.  
✅ Über GitHub Pages kostenfrei und wartungsarm gehostet werden.

### Was die Website NICHT KANN (Grenzen):
❌ **Kein CMS / Backend**: Inhalte (z. B. neue News-Beiträge) können nicht über eine Admin-Oberfläche eingepflegt werden, sondern erfordern direkte Änderungen im HTML-Code.  
❌ **Keine serverseitige Dynamik**: Es gibt kein Kontaktformular-Backend, keine Datenbankabfragen und kein dynamisches Filtern von Fundobjekten.  
❌ **WebGL-Abhängigkeit**: Auf sehr alten Mobilgeräten ohne WebGL-Unterstützung rendert `<model-viewer>` nicht interaktiv, sondern zeigt das definierte `poster`-Bild an.

---

## 6. Bauanleitung zur exakten Reproduktion (Prompt Blueprint für Kimi / LLMs)

Um diese Website in einem KI-Generator wie Kimi, ChatGPT oder Claude 1:1 nachzubauen, kann folgender Prompt genutzt werden:

```text
Erstelle eine einseitige Landingpage für ein wissenschaftliches KI-Archäologie-Projekt ("LEGION") mit folgendem Tech-Stack und Design-System:

1. TECH STACK:
- HTML5, Vanilla CSS3, Vanilla JavaScript (ES6+).
- Einbindung von Google <model-viewer> (CDN: https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js) für 3D GLB-Modelle.
- Lokale Web Fonts (WOFF2): 'Zilla Slab' (Headlines) und 'Inter' (Fließtext) unter assets/fonts/.

2. DESIGN SYSTEM (CSS Variables):
- Dark Mode Background: #0a0a0a
- Terracotta (Akzent 1): #D46A43
- Cyan (Akzent 2): #00B5CC
- Brand Bridge (Akzent 3): #6A8F87
- Cards: Glassmorphism (background: rgba(255,255,255,0.03), border: 1px solid rgba(255,255,255,0.05))
- Card Bottom Borders: 4px solid Akzentfarben.

3. SEITENSTRUKTUR:
- Fixed Nav mit Logo, Ankerlinks und Hamburger-Menü für Mobile.
- Hero Section: Titel, Untertitel, CTA-Button und 3D <model-viewer> mit Prozent-Ladebalken.
- News Grid: Cards mit 16:9 Bild, Fotocredit-Tooltip und scrollbarem Textbereich mit mask-image Fade.
- Challenge Section: 3-Grid mit je einem interaktiven <model-viewer>.
- Team Section: Zuweisung OeAI vs CVL mit ORCID & LinkedIn SVG Links.
- Partners Section: Auto-fit Grid für Partner-Logos.
- Footer: Funding Details (Heritage Science Austria 2.0), 3D-Credits, CC BY 4.0 & MIT Shields, Side-Dot Navigation rechts.

4. JAVASCRIPT LOGIK:
- Smooth LERP Scroll-Sync für die Drehung des Hero-3D-Modells.
- Progress-Listener für den 3D-Ladebalken.
- Scroll-Spy für Navigations-Links & Side-Dots.
- Dynamische updateNewsScrollFades() für vertikale Masken-Fades in Text-Cards.
```

---
*Ende des Manifests — Erstellt für das LEGION-Projekt (Heritage Science Austria 2.0).*

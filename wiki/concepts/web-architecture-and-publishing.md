---
title: "Web Architecture & Publishing — SuleimanBioinformatics.github.io"
repo: "SuleimanBioinformatics/SuleimanBioinformatics.github.io"
organization: "SuleimanBioinformatics"
type: concept
languages: [en, az]
tags: [llm-wiki, concept, vanilla-js, canvas-3d, svg, seo, github-pages]
created: 2026-12-20
updated: 2026-12-20
---

# Web Architecture & Publishing / Veb Arxitektura və Nəşr

## 🇬🇧 English

### Pure Client-Side Architecture (`js/tools.js` + `js/app.js`)
Deployed statically on GitHub Pages with `.nojekyll` and zero external JS runtime frameworks:
- **`GenomicAnalyzer` (`js/tools.js`):** Cleans FASTA/DNA strings, computes nucleotide counts, GC/AT content, global GC-skew and AT-skew, sliding-window GC-skew (`computeSlidingGCSkew`), reverse complement, and renders an inline SVG chart (`renderGCSkewSVG`).
- **`HydropathyAnalyzer` (`js/tools.js`):** Applies the 1982 Kyte-Doolittle hydropathy scale across configurable sliding windows (`computeProfile`) and draws an SVG profile (`renderHydropathySVG`).
- **`BiomolecularViewer3D` (`js/tools.js`):** Uses HTML5 2D Canvas (`canvas.getContext('2d')`, HiDPI-scaled with `devicePixelRatio`) to project 3D molecular coordinates (`rotX`, `rotY`, `zoom`) with mouse/touch drag controls, supporting `'ribbon'`, `'atoms'`, and `'spacefill'` display modes (defaulting to `'insulin'`).
- **`js/app.js` Controller:** Manages dark/light theme persistence (`localStorage` `'sb-theme'`), `.tool-tab-btn` panels, preset buttons (`[data-dna-preset]`, `[data-pep-preset]`, `[data-struct-preset]`), mobile navigation, and async filtering of `data/curricula.json` (`initCurriculaExplorer()`).

### Enterprise SEO, PWA & Security Metadata
- `index.html` embeds Schema.org JSON-LD (`Organization`, `Person`, `ContactPoint`, `WebSite` with `SearchAction`, 3 `WebApplication` tool definitions, 2 `Course` definitions, and `FAQPage`).
- `manifest.json` registers 5 PWA shortcuts (`GC-Skew`, `Hydropathy`, `3D Canvas`, `Biopython`, `Cambridge ML`).
- `sitemap.xml`, `robots.txt`, `humans.txt`, and `.well-known/security.txt` (`Preferred-Languages: en, az`) complete discovery and responsible disclosure.

### Cross-References
- [Wiki Index](../index.md) | [Portal Overview](../overview.md) | [Site Structure & Pages](../entities/site-structure-and-pages.md) | [Portal & Content Map](../syntheses/portal-and-content-map.md) | [Raw Sources](../raw/README.md) | [Log](../log.md) | [README.md](../../README.md)

---

## 🇦🇿 Azərbaycan dili

### Tam Müştəri Tərəfli Arxitektura (`js/tools.js` + `js/app.js`)
`.nojekyll` ilə və xarici JS çərçivəsi olmadan GitHub Pages üzərində statik yayımlanır:
- **`GenomicAnalyzer` (`js/tools.js`):** FASTA/DNT ardıcıllıqlarını təmizləyir, nukleotid sayını, GC/AT faizini, qlobal və sürüşən pəncərəli GC-skew göstəricisini (`computeSlidingGCSkew`), əks-komplementi hesablayır və SVG qrafik (`renderGCSkewSVG`) qurur.
- **`HydropathyAnalyzer` (`js/tools.js`):** 1982-ci il Kyte-Doolittle şkalası ilə tənzimlənən pəncərə üzrə hidropatiya profili (`computeProfile`) və SVG qrafiki (`renderHydropathySVG`) yaradır.
- **`BiomolecularViewer3D` (`js/tools.js`):** `devicePixelRatio` dəstəkli 2D Canvas (`canvas.getContext('2d')`) üzərində 3D koordinat proyeksiyası (`rotX`, `rotY`, `zoom`) həyata keçirir; siçan/toxunma ilə fırlatma və `'ribbon'`, `'atoms'`, `'spacefill'` rejimlərini dəstəkləyir (ilkin model: `'insulin'`).
- **`js/app.js` İdarəedicisi:** Qaranlıq/işıqlı tema yaddaşını (`localStorage` `'sb-theme'`), alət tablarını, hazır nümunə düymələrini, mobil menyunu və `data/curricula.json` axtarışını (`initCurriculaExplorer()`) idarə edir.

### SEO, PWA və Təhlükəsizlik Metadatası
- `index.html` Schema.org JSON-LD (`Organization`, `Person`, `ContactPoint`, `WebSite`, 3 `WebApplication`, 2 `Course` və `FAQPage`) qrafını daxil edir.
- `manifest.json` 5 PWA qısayolu (`GC-Skew`, `Hydropathy`, `3D Canvas`, `Biopython`, `Cambridge ML`) təyin edir.
- `sitemap.xml`, `robots.txt`, `humans.txt` və `.well-known/security.txt` (`Preferred-Languages: en, az`) faylları indeksləmə və təhlükəsizlik əlaqəsini tamamlayır.

### Çarpaz Keçidlər
- [Viki İndeksi](../index.md) | [Portal İcmalı](../overview.md) | [Sayt Strukturu və Səhifələr](../entities/site-structure-and-pages.md) | [Portal və Məzmun Xəritəsi](../syntheses/portal-and-content-map.md) | [Xam Mənbələr](../raw/README.md) | [Jurnal](../log.md) | [README.md](../../README.md)

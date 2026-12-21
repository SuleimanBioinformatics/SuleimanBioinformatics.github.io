---
title: "AGENTS.md — Karpathy LLM Wiki Schema"
repo: "SuleimanBioinformatics/SuleimanBioinformatics.github.io"
organization: "SuleimanBioinformatics"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, agents, bioinformatics, github-pages]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — LLM Wiki Schema & Maintainer Contract

## 🇬🇧 English

### Purpose & Scope
This repository (`SuleimanBioinformatics/SuleimanBioinformatics.github.io`) hosts the public static portal and client-side computational biology suite for **SuleimanBioinformatics** (`https://suleimanbioinformatics.github.io/`). It follows the **3-Layer Karpathy LLM Wiki Architecture** inside [`wiki/`](wiki/index.md):

1. **Layer 1 — Raw Sources (Read-Only):** 11 HTML pages (`index.html`, `about/`, `curricula/`, `ecosystem/`, `research/`, `tools/`), `css/style.css`, `js/app.js`, `js/tools.js`, `data/curricula.json`, `assets/`, SEO/security metadata (`robots.txt`, `sitemap.xml`, `manifest.json`, `humans.txt`, `.well-known/security.txt`), `.nojekyll`, `LICENSE`, and [`README.md`](README.md).
2. **Layer 2 — Compiled Bilingual Wiki ([`wiki/index.md`](wiki/index.md)):** Interlinked English + Azerbaijani documentation across [`wiki/overview.md`](wiki/overview.md), [`wiki/entities/site-structure-and-pages.md`](wiki/entities/site-structure-and-pages.md), [`wiki/concepts/web-architecture-and-publishing.md`](wiki/concepts/web-architecture-and-publishing.md), [`wiki/syntheses/portal-and-content-map.md`](wiki/syntheses/portal-and-content-map.md), [`wiki/raw/README.md`](wiki/raw/README.md), and [`wiki/log.md`](wiki/log.md).
3. **Layer 3 — Schema (`AGENTS.md` & [`CLAUDE.md`](CLAUDE.md)):** Governance rules for frontmatter, bilingual parity, link integrity, and append-only logging.

### Strict Invariants
- **Bilingual Requirement:** Every wiki `.md` file MUST contain complete English (`🇬🇧 English`) and Azerbaijani (`🇦🇿 Azərbaycan dili`) sections.
- **YAML Frontmatter:** Every `.md` file MUST carry `title`, `repo`, `organization`, `type`, `languages`, `tags`, `created`, `updated`.
- **Zero Orphan & Zero Broken Links:** Every wiki page MUST link to [`wiki/index.md`](wiki/index.md) and cross-link across [`wiki/overview.md`](wiki/overview.md), [`wiki/raw/README.md`](wiki/raw/README.md), [`wiki/log.md`](wiki/log.md), and [`README.md`](README.md).
- **Grounded Accuracy:** Reference only real client-side modules (`GenomicAnalyzer`, `HydropathyAnalyzer`, `BiomolecularViewer3D` using 2D Canvas projection) and real routes/data observed on disk.

---

## 🇦🇿 Azərbaycan dili

### Məqsəd və Əhatə Dairəsi
Bu repozitoriya (`SuleimanBioinformatics/SuleimanBioinformatics.github.io`) **SuleimanBioinformatics** təşkilatının rəsmi statik veb portalını və brauzerdaxili hesablama biologiyası alətlərini (`https://suleimanbioinformatics.github.io/`) saxlayır. Bilik bazası [`wiki/`](wiki/index.md) qovluğunda **3 Qatlı Karpathy LLM Wiki Arxitekturası** üzrə qurulub:

1. **Qat 1 — Xam Mənbələr (Yalnız Oxumaq Üçün):** 11 HTML səhifəsi (`index.html`, `about/`, `curricula/`, `ecosystem/`, `research/`, `tools/`), `css/style.css`, `js/app.js`, `js/tools.js`, `data/curricula.json`, `assets/`, SEO/təhlükəsizlik faylları (`robots.txt`, `sitemap.xml`, `manifest.json`, `humans.txt`, `.well-known/security.txt`), `.nojekyll`, `LICENSE` və [`README.md`](README.md).
2. **Qat 2 — İkidilli Tərtib Edilmiş Viki ([`wiki/index.md`](wiki/index.md)):** [`wiki/overview.md`](wiki/overview.md), [`wiki/entities/site-structure-and-pages.md`](wiki/entities/site-structure-and-pages.md), [`wiki/concepts/web-architecture-and-publishing.md`](wiki/concepts/web-architecture-and-publishing.md), [`wiki/syntheses/portal-and-content-map.md`](wiki/syntheses/portal-and-content-map.md), [`wiki/raw/README.md`](wiki/raw/README.md) və [`wiki/log.md`](wiki/log.md) üzərində İngilis + Azərbaycan dillərində sənədləşmə.
3. **Qat 3 — Sxem (`AGENTS.md` və [`CLAUDE.md`](CLAUDE.md)):** YAML başlıqları, ikidilli tarazlıq, keçid tamlığı və jurnal qaydaları.

### Məcburi Qaydalar
- **İkidilli Tələb:** Hər viki `.md` faylında tam İngilis (`🇬🇧 English`) və Azərbaycan (`🇦🇿 Azərbaycan dili`) bölmələri olmalıdır.
- **YAML Başlıq Standartı:** Hər `.md` faylında `title`, `repo`, `organization`, `type`, `languages`, `tags`, `created`, `updated` sahələri olmalıdır.
- **Qırıq Keçidsiz və Yetimsiz Qraf:** Bütün səhifələr [`wiki/index.md`](wiki/index.md), [`wiki/overview.md`](wiki/overview.md), [`wiki/raw/README.md`](wiki/raw/README.md), [`wiki/log.md`](wiki/log.md) və [`README.md`](README.md) ilə əlaqələndirilməlidir.
- **Dəqiqlik Tələbi:** Yalnız diskdə mövcud olan real JS modullarını (`GenomicAnalyzer`, `HydropathyAnalyzer`, 2D Canvas proyeksiyalı `BiomolecularViewer3D`) və marşrutları sənədləşdirin.

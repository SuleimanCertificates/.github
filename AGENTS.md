---
title: "AGENTS.md — SuleimanCertificates/.github LLM Wiki Schema"
repo: "SuleimanCertificates/.github"
organization: "SuleimanCertificates"
type: schema
languages: [en, az]
tags: [llm-wiki, schema, certificates, credentials, registry, portfolio, rest-api]
created: 2026-12-20
updated: 2026-12-20
---

# AGENTS.md — SuleimanCertificates/.github

> Bilingual Karpathy 3-Layer LLM Wiki Schema (AI Agents & Coding Assistants / AI Agentləri və Kodlaşdırma Köməkçiləri)

## 🇬🇧 English

### 1. Purpose & Architecture (3 Layers)
This repository implements the **Karpathy 3-Layer LLM Wiki** pattern for [`SuleimanCertificates/.github`](https://github.com/SuleimanCertificates/.github), the GitHub organization meta-repository for **SuleimanCertificates** (Official Registry of 36 Verified International Certificates and Academic Credentials).

1. **Layer 1 — Immutable Raw Sources:** Existing repository documentation, templates, licenses, and brand assets remain completely untouched. They are cataloged in [`wiki/raw/README.md`](wiki/raw/README.md).
2. **Layer 2 — Curated Bilingual Wiki (`wiki/`):**
   - [`wiki/index.md`](wiki/index.md) — Central navigation hub & Obsidian Graph root
   - [`wiki/overview.md`](wiki/overview.md) — Organization profile, research/engineering mission & repository architecture
   - [`wiki/entities/organization-profile.md`](wiki/entities/organization-profile.md) — Verified inventory of `profile/README.md`, templates, docs & brand assets
   - [`wiki/concepts/community-and-governance.md`](wiki/concepts/community-and-governance.md) — How GitHub `.github` special repository governance works for `SuleimanCertificates`
   - [`wiki/syntheses/org-ecosystem-map.md`](wiki/syntheses/org-ecosystem-map.md) — Synthesis of how `.github` serves the ecosystem & Obsidian vault hub
   - [`wiki/raw/README.md`](wiki/raw/README.md) — Immutable Layer 1 catalog
   - [`wiki/log.md`](wiki/log.md) — Chronological ingestion & audit log
3. **Layer 3 — Schema & Agent Rules:** Defined in [`AGENTS.md`](AGENTS.md) and [`CLAUDE.md`](CLAUDE.md).

### 2. Strict Grounding & Editing Rules
- **100% Grounded:** Never invent modules, datasets, workflows, licenses, or files not present on disk or explicitly documented in raw repo sources.
- **Bilingual Parity:** Every `.md` file inside `wiki/` MUST contain complete, equivalent **English** (`🇬🇧 English`) and **Azerbaijani** (`🇦🇿 Azərbaycan dili`) sections.
- **YAML Frontmatter:** Every `.md` file in `wiki/` (and schema files) MUST maintain valid YAML frontmatter (`title`, `repo`, `organization`, `type`, `languages`, `tags`, `created`, `updated`).
- **Zero Orphan Pages / Zero Broken Links:** Every new or updated page MUST be linked from [`wiki/index.md`](wiki/index.md) and cross-linked using relative Markdown links.
- **Read-Only Raw Sources:** Never modify pre-existing raw files when updating the wiki. Never run `git commit` or `git push` unless explicitly instructed.

### 3. Existing Raw Markdown Docs on Disk
- [`profile/README.md`](profile/README.md)

---

## 🇦🇿 Azərbaycan dili

### 1. Məqsəd və Arxitektura (3 Qat)
Bu repozitoriya **SuleimanCertificates** təşkilatının (36 Təsdiqlənmiş Beynəlxalq Sertifikat və Akademik Nailiyyətin Rəsmi Elektron Reyestri) GitHub meta-repozitoriyası olan [`SuleimanCertificates/.github`](https://github.com/SuleimanCertificates/.github) üçün **Karpathy 3-Qatlı LLM Wiki** arxitekturasını tətbiq edir.

1. **1-ci Qat — Dəyişməz Xam Mənbələr:** Mövcud repozitoriya sənədləri, şablonlar, lisenziyalar və brend aktivləri tamamilə toxunulmaz qalır. Onlar [`wiki/raw/README.md`](wiki/raw/README.md) faylında kataloqlaşdırılıb.
2. **2-ci Qat — İkidilli Kurasiya Olunmuş Wiki (`wiki/`):**
   - [`wiki/index.md`](wiki/index.md) — Mərkəzi naviqasiya mərkəzi və Obsidian Qraf kökü
   - [`wiki/overview.md`](wiki/overview.md) — Təşkilat profili, missiya və repozitoriya arxitekturası
   - [`wiki/entities/organization-profile.md`](wiki/entities/organization-profile.md) — `profile/README.md`, şablonlar, sənədlər və aktivlərin yoxlanılmış inventarı
   - [`wiki/concepts/community-and-governance.md`](wiki/concepts/community-and-governance.md) — `SuleimanCertificates` üçün `.github` xüsusi repozitoriyasının idarəetmə mexanizmi
   - [`wiki/syntheses/org-ecosystem-map.md`](wiki/syntheses/org-ecosystem-map.md) — `.github` repozitoriyasının ekosistem və Obsidian vault mərkəzi kimi sintezi
   - [`wiki/raw/README.md`](wiki/raw/README.md) — Dəyişməz 1-ci qat kataloqu
   - [`wiki/log.md`](wiki/log.md) — Xronoloji daxiletmə və audit jurnalı
3. **3-cü Qat — Sxem və Agent Qaydaları:** [`AGENTS.md`](AGENTS.md) və [`CLAUDE.md`](CLAUDE.md) fayllarında müəyyən edilir.

### 2. Sərt Əsaslandırma və Redaktə Qaydaları
- **100% Real Faktlara Əsaslanma:** Diskdə mövcud olmayan və ya xam mənbələrdə açıq şəkildə qeyd olunmayan modulları, dataları, iş axınlarını və faylları heç vaxt uydurmayın.
- **İkidilli Bərabərlik:** `wiki/` daxilindəki hər `.md` faylında tam və paralel **İngilis** (`🇬🇧 English`) və **Azərbaycan** (`🇦🇿 Azərbaycan dili`) bölmələri olmalıdır.
- **YAML Ön Məlumatı:** Bütün wiki `.md` fayllarında düzgün YAML frontmatter sahələri saxlanmalıdır.
- **Sıfır Yetim Səhifə / Sıfır Qırıq Keçid:** Hər səhifə [`wiki/index.md`](wiki/index.md) faylından və əlaqəli səhifələrdən nisbi Markdown keçidləri ilə bağlanmalıdır.
- **Xam Mənbələrə Toxunulmazlıq:** Wiki yenilənərkən mövcud xam faylları redaktə etməyin; ayrıca tapşırıq olmadan `git commit` və ya `git push` icra etməyin.

### 3. Diskdəki Mövcud Xam Markdown Sənədləri
- [`profile/README.md`](profile/README.md)

*Companion Schema:* [CLAUDE.md](CLAUDE.md)

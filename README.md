# BioResearch — Biomedical Literature Research Platform

**Tagline:** *Discover Science. Understand Evidence.*

BioResearch is a standalone, responsive, installable Progressive Web App (PWA) for discovering biomedical publications, inspecting study metadata, comparing research papers side by side, classifying study designs transparently, and maintaining an offline-capable personal research library.

- **Zero AI / LLM integration** — no AI-generated summaries, conclusions, or scores
- **Zero fabricated data** — all records come directly from live public scientific APIs
- **Zero mandatory API keys or backend** — runs directly in the browser and works on static hosting
- **Compact filter UX** — collapsible filter drawer with quick sort and Open Access toggles
- **Offline personal library** — saved papers, collections, notes, and history stored locally in IndexedDB

---

## Project Files

- `index.html` — Complete standalone HTML5, modern CSS, and modular ES6+ Vanilla JavaScript application
- `sw.js` — Service Worker (`bioresearch-shell-v2`) for offline application shell caching
- `manifest.webmanifest` — Web App Manifest for desktop and mobile PWA installation
- `icon.svg` — Application vector icon
- `README.md` — Project documentation and deployment guide

---

## Live Research API Integrations (8 Open Providers)

All 8 providers run independently in parallel (`Promise.all` with timeouts, `AbortController` cancellation, bounded retries, and local IndexedDB response caching). A failure or rate limit in one provider never blocks results from the others.

1. **Europe PMC** (`https://www.ebi.ac.uk/europepmc/webservices/rest/search`)
   - Keyless CORS-supported biomedical literature & PMC full-text metadata (`format=json`, `resultType=core`, `cursorMark`).
2. **PubMed NCBI E-utilities** (`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`)
   - Uses `esearch.fcgi` + `efetch.fcgi` XML parsing (via `DOMParser`) with `esummary.fcgi` JSON fallback; optional `api_key`.
3. **ClinicalTrials.gov v2 REST API** (`https://clinicaltrials.gov/api/v2/studies`)
   - Free NIH clinical study registry supporting keyword queries, `NCT` trial ID lookups, and token pagination.
4. **OpenAlex Works API** (`https://api.openalex.org/works`)
   - Keyless page-based access with `abstract_inverted_index` reconstruction, citation counts, retraction flags, and OA indicators; optional free `api_key` enables cursor pagination and higher daily limits.
5. **Crossref Works API** (`https://api.crossref.org/works`)
   - DOI resolution, bibliographic metadata, references, retraction relations, and optional `mailto` polite parameter.
6. **DOAJ API** (`https://doaj.org/api/search/articles/`)
   - Directory of Open Access Journals article search.
7. **HAL Open Archive** (`https://api.archives-ouvertes.fr/search/`)
   - CNRS / CCSD open scholarly repository and preprints.
8. **DataCite REST API** (`https://api.datacite.org/dois`)
   - Open scientific datasets, preprints, and DOI metadata.

---

## Core Capabilities

- **Literature Search & Deduplication:** Search by topic, disease, gene, protein, drug, author, DOI, PMID, PMCID, or NCT ID; deduplicates by DOI, PMID, PMCID, and conservative title+author+year matching.
- **Paper Detail View:** Full metadata, structured/unstructured abstracts, MeSH descriptors, references, retraction/preprint alerts, personal notes, collection assignment, and APA / Vancouver / BibTeX / RIS citations.
- **Study Comparator:** Side-by-side comparison of 2–5 studies with strict provenance labels (`Source Metadata`, `Abstract Text`, or `Not Available`) and CSV export.
- **Evidence Explorer:** Transparent rule-based classification across 14 study designs with confidence levels (`High`, `Medium`, `Low`, or `Unknown` fallback) — without equating publication type with study quality or generating clinical recommendations.
- **Biological Topic Explorer:** 12 biomedical disciplines with live starting queries.
- **Personal Research Library:** Offline IndexedDB persistence for saved papers, custom collections, notes, search/view history, CSV/JSON/BibTeX/RIS exports, and validated JSON backup/restore.

---

## Deployment Instructions

Service Workers and PWA installation require a secure context (`https://` or `http://localhost`). Do not test PWA features via `file://`.

### Local Development / Testing
```bash
# Option 1: Python 3
python3 -m http.server 8080

# Option 2: Node.js
npx serve .

Then open `http://localhost:8080/index.html` in Chrome, Edge, or Firefox.

### Static Hosting (GitHub Pages / Netlify / Cloudflare Pages)
1. Upload `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, and `README.md` to your repository root (or `/docs`).
2. Enable GitHub Pages (or deploy to your static host) over `https://`.
3. Open the live URL on desktop or Android Chrome to use and install the PWA.

---

## Optional Configuration & Known Limitations

- **Optional Keys (Never Mandatory):**
  - **OpenAlex API Key** (Settings): Keyless access shares a per-IP daily budget; a free OpenAlex key increases daily limits and enables cursor pagination.
  - **NCBI API Key** (Settings): Raises PubMed rate limits from 3 requests/second to 10 requests/second.
  - **Contact Email** (Settings): Sent only if entered by the user for polite API routing (never fabricated).
- **Abstract-Only Scope:** Public metadata APIs generally return bibliographic metadata and abstracts rather than full manuscript PDFs unless an Open Access full-text link is available. Missing comparator fields are explicitly marked `Not Available`.
- **Browser CORS & Network Environment:** Live queries rely on upstream API availability and browser CORS policies. Any individual provider error or rate limit (`429`) is isolated per adapter so remaining providers continue returning results.
- **Offline Behavior:** Offline mode serves the cached app shell and full IndexedDB library/notes/comparisons; live API searches require an active internet connection.

---

## Creator

**Aathir Hussain Bhat** (`@bhat_boyka`) · BHAT-NETWORK  
- Network: https://aathir-hussain-bhat.github.io/BHAT-NETWORK-/  
- GitHub: https://github.com/Aathir-Hussain-Bhat  
- YouTube: https://youtube.com/@aathir_hussain_bhat.?si=3XMwPJfQZ4JHKisR  
- LinkedIn: https://www.linkedin.com/in/bhat-boyka-549892414  
- Instagram: https://www.instagram.com/bhat_boyka/  
- Facebook: https://www.facebook.com/AathirHussainBhat/  
- TAAFT: https://theresanaiforthat.com/@bhatboyka/

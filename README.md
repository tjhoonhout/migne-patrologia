# Migne Patrologia Cursus Completus (Digital TEI Edition)

A complete, machine-readable, column- and page-anchored digital edition of Jacques-Paul Migne's *Patrologia Cursus Completus* (with *Patrologia Orientalis* and its companion *Patrologia Syriaca*) in clean UTF-8 Markdown, converted from TEI XML transcriptions (Open Greek and Latin / Perseus / Corpus Corporum / The Faith Received).

This edition replaces raw historical OCR with curated polytonic Greek, Latin, and Eastern Christian source texts, providing universal milestone anchors (`{#pl.VOL.COL}`, `{#pg.VOL.COL}`, `{#por.VOL.pN}`, and `{#por.ps.pN}`) for exact scholarly citation and computational retrieval.

```text
migne-patrologia/
├── README.md
├── migne_manifest.json          # Complete JSON catalogue of 14,880 files across 12,490 works
├── Patrologia_Graeca/           # 161 volumes (PG 1–161) — 5,523 files across 3,133 works (2,463 grc, 1 syc, 3,059 la column siblings)
├── Patrologia_Latina/           # 220 populated volumes within PL 1–221 (vols. 32–47 cover Augustine) — 8,967 la files
└── Patrologia_Orientalis/      # 58 volumes (po-ps + 57 PO tomes across 1–59) — 390 source-language files across 9 languages
```

---

## 1. Corpus Overview & Editorial Standards

| Feature | Earlier OCR / Export | Clean Rebuilt Edition (This Release) |
| :--- | :--- | :--- |
| **Patrologia Latina (PL)** | Filename collisions and untrimmed English section headers | **8,967 `.la.md` files** (521,060 anchors; English headings and redundant volume markers stripped) |
| **Patrologia Graeca (PG)** | Mixed AI/sidecar English noise; Latin columns omitted | **5,523 files across 3,133 works** (230,868 anchors): `2,463` `.grc.md`, `1` `.syc.md` (`pg/7`), and `3,059` `.la.md` Migne Latin column siblings linked via `work:` and `translation-of:`; `16` empty/title-page stubs excluded |
| **Patrologia Orientalis (PO)** | AI/printed English mixed under `.po.md` and `po.` anchors | **390 original-language files** (29,395 anchors) across `9` ISO codes (`syc` 142, `grc` 87, `ar` 49, `gez` 45, `hy` 30, `cop` 16, `ka` 12, `chu` 5, `la` 4); `po-ps` split from PO tomes; `10` AI-English-only files excluded |
| **Filename Collisions** | Truncated slugs silently overwrote earlier works | **374 colliding filenames disambiguated** by source work identifier; zero overwrites |
| **Citation Milestones** | Colliding `po.` prefix; duplicated intra-file milestones | **781,323 unique milestones** across `pl.`, `pg.`, and `por.` (`por.ps.` for *Patrologia Syriaca*) |

*Note on upstream source quality*: three PG works still carry isolated untagged OCR-English paragraphs inherited directly from non-English sections of the upstream TEI XMLs (`pg/3018` in PG 87, `pg/1970` in PG 92, and `pg/2076` in PG 104).

---

## 2. Directory Structure & File Metadata

Treatises are partitioned by volume directories (`pl-001`..`pl-221`, `pg-001`..`pg-161`, `po-ps`, `po-001`..`po-059`). Every Markdown document opens with YAML frontmatter:

```yaml
---
id: pg.044.578.grc
work: pg.044.578
title: "On the Making of Man (De Hominis Opificio)"
creator: "Gregory of Nyssa"
language: grc
original-language: yes
authority-type: father
edition: "PG 44"
columns: "123–197"
source: "Patrologiae Cursus Completus, Series Graeca (ed. J.-P. Migne)"
derived-from: "The Faith Received TEI XML (pg/578.xml)"
status: current
anchors: "migne-column — {#pg.44.colN}"
---
```

When a PG treatise also preserves Migne's historical Latin column text, its sibling file shares the same `work:` identifier (`pg.044.578`) and links back via `translation-of: pg.044.578.grc` (`id: pg.044.578.la`, `language: la`).

### Universal Column & Page Milestones

Migne column numbers (`pl.`, `pg.`) and PO/PS page numbers (`por.`, `por.ps.`) are marked inline throughout the body:

```markdown
[123] {#pg.44.123}

### ΤΟΥ ΕΝ ΑΓΙΟΙΣ ΓΡΗΓΟΡΙΟΥ ΝΥΣΣΗΣ ΠΕΡΙ ΚΑΤΑΣΚΕΥΗΣ ΑΝΘΡΩΠΟΥ.
Εἰ ταῖς διὰ τῶν χρημάτων τιμαῖς ἔδει γεραίρειν τοὺς κατʼ ἀρετὴν διαφέροντας...
```

---

## 3. Computational Search & Manifest Retrieval

Because every volume is partitioned into UTF-8 Markdown files with unique milestone anchors, the corpus can be queried directly with `ripgrep` or indexed via SQLite:

```bash
# Search for polytonic Greek terms across the Greek Fathers
rg -i "ἐπέκτασις" Patrologia_Graeca/

# Search for Latin dogmatic terms across the Latin Fathers
rg -i "Trinitatis" Patrologia_Latina/

# Jump directly to a Migne column or PO page anchor
rg "\{#pg\.44\.123\}" Patrologia_Graeca/
rg "\{#por\.ps\.p2\}" Patrologia_Orientalis/
```

### Python Manifest Querying

`migne_manifest.json` maps every volume and file (`id`, `work`, `file`, `filename`, `title`, `author`, `language`, `columns`, and `translation_of` where applicable):

```python
import json

with open("migne_manifest.json", "r", encoding="utf-8") as f:
    manifest = json.load(f)

# Inspect treatises in PG 44 (St Gregory of Nyssa)
for treatise in manifest["PG"]["44"]["treatises"]:
    print(f"{treatise['id']} [{treatise['language']}, {treatise['columns']}] {treatise['title']} -> {treatise['file']}")
```

---

## 4. Provenance & Acknowledgements

- **Migne Patrologia Cursus Completus**: Originally published by Abbé Jacques-Paul Migne (Paris, 1844–1866); **Patrologia Orientalis** edited by R. Graffin & F. Nau; public domain worldwide.
- **TEI Transcriptions**: Open Greek and Latin Project (University of Leipzig), Perseus Digital Library (Tufts University), Corpus Corporum (Universität Zürich), and The Faith Received (Mere Orthodoxy).
- **Curated & Anchored Edition**: Processed, anchored, and catalogue-indexed by Tobias Hoonhout and Anthony Stratford.

# Glossary — the two names

Two different things carry two different names. Keeping them apart is what stops the
documentation (and the catalog reviewer) from reading a claim into a word that is not there.

| Concept | Español (canonical) | English (descriptive) | Abbrev. | Never call it |
|---|---|---|---|---|
| the navigation / filter technique | **Facetado por vecindario de co-ocurrencias** | co-occurrence neighborhood faceting | **FVC** | "semantic search", "AI filter", "recommender", "smart search" |
| the tag language it navigates | **Lenguaje de síntesis de intencionalidad** | intentionality-synthesis language | **LSI** | "folksonomy", "keywords", "tags" (alone) |
| the working metaphor (chat / UI only) | **paraguas** | umbrella | — | never as the technical name |

The **abbreviation is for code and chat only**; in prose the full Spanish name is written
out. Acronyms collide (FVC, ICF, ECO all exist somewhere), the full phrase does not. Do not
shorten it to "vecindario" alone: in search engines a *neighborhood facet* is a **geographic**
facet (hotels by barrio). Always the full phrase: *vecindario de co-ocurrencias*.

> **Retired name.** This technique was first called *facetado inclusivo por co-ocurrencia
> (FIC)*. It was renamed because in the search industry *inclusive facet* means **OR**
> (disjunctive selection), which is not what happens here. The word "inclusive" is no
> longer part of the name or of the definition.

---

## 1. Facetado por vecindario de co-ocurrencias (FVC)

**Definition.** A faceted navigation over an archive whose items carry several tags, in
which the **domain of values of the facet is not the vocabulary but the co-occurrence
neighbourhood of the current selection**, recomputed at every step, with each value's count
taken inside the current result set.

### 1.1 Formal definition

```
A            the archive (sessions, bookmarks, notes)
T            the tag vocabulary
tags(x) ⊆ T  the tags of item x
S ⊆ T        the current selection (0..N tags)

R(S) = { x ∈ A : S ⊆ tags(x) }                     the result set
N(S) = { t ∈ T : R(S ∪ {t}) ≠ ∅ }                  the NEIGHBOURHOOD of S — the facet's domain
c_S(t) = | { x ∈ R(S) : t ∈ tags(x) } | = | R(S ∪ {t}) |   the count in row t
```

The facet is the function `S ↦ N(S)`. Three immediate facts: `N(∅) = T` (nothing selected,
the whole vocabulary is shown); `N(S)` is a subset of `T`, in general strictly smaller
(measured on a real vault: 573 → 244 → 60); and `c_S(t) ≥ 1` for every t shown.

### 1.2 The three lemmas (what makes the name accountable)

| Lemma | Statement | What it guarantees on screen |
|---|---|---|
| **Safe count** | `∀ t ∈ N(S): c_S(t) = c_{S∪{t}}(t) ≥ 1` | The number in the row is exactly what you get when you click it: a dead end cannot exist |
| **Neighbourhood monotonicity** | `S ⊆ S' ⇒ N(S') ⊆ N(S)` | As the selection accumulates the list shrinks with it — the umbrella closes as a funnel over the *list* too |
| **Containment** | `R(S) ≠ ∅ ⇒ S ⊆ N(S)` | The active chips stay inside the facet; nothing disappears under the user's feet |

All three were checked against the definition on 3 000 random archives (every sampled archive
holds). The first one is the one that matters: it is a theorem, not a promise.

### 1.3 The neighbourhood is conjunctive (this is what separates it from "related tags")

`N(S) ≠ ∩_{s∈S} N_pair(s)`. The pairwise neighbourhoods are larger: a tag `t` can co-occur
with `s₁` in one item and with `s₂` in another without ever sharing an item with both.
A *related tags* panel offers exactly that over-approximation. FVC requires an item that
contains **S whole plus t**: `t ∈ N(S) ⟺ ∃ x ∈ A : S ∪ {t} ⊆ tags(x)`.

### 1.4 What it is not

- **Not semantic.** No embedding, no language model, no vector of meaning: co-occurrence is
  a count of items. The meaning lives in the tags the owner assigns (see LSI), not in the
  algorithm.
- **No ranking model, no recommendation, no clustering, no graph** (yet).
- **Not a plain filter.** The filter is the effect on the result set; the technique is about
  how the vocabulary one is choosing from is regenerated.

### 1.5 Against the neighbours (the one-line answer to a sceptic reviewer)

| System | Domain of values of the facet | Count | On click |
|---|---|---|---|
| standard faceting | `T`, fixed | inside the result set | AND; can hit 0 |
| disjunctive facet (e-commerce) | `T`, fixed (to keep options comparable) | inside the result set | AND; other values remain, at 0 / dimmed |
| related tags (Flickr / Delicious) | pairwise neighbourhood of **one** tag | global or pairwise | does not compose a selection; a side suggestion |
| **FVC** | `N(S)` **regenerated**, conjunctive | inside the current set, per row | AND, **never 0** by construction |

> "It is the facet whose domain of values is a function of the selection instead of the
> vocabulary."

### 1.6 Prior art (credit where it is due, honesty about what is new)

Words and parts that already exist in the literature:

| Part | Source |
|---|---|
| faceted classification (item described by several coordinates, not a hierarchy) | Ranganathan, *Colon Classification*, 1933 |
| faceted navigation; parametric search "often leads to empty result sets" | Hearst, *Search User Interfaces*, ch. 8 (2009) |
| counts inside the result set / disjunctive facets (facet counts computed without the facet's own filter) | Algolia, Meilisearch, Solr (`tag` + exclude) — standard e-commerce practice |
| related tags by co-occurrence ("tags that are co-assigned to the same items as the target tag") | Flickr / Delicious ~2004-05; Hearst ch. 8 |
| statistically significant co-occurring terms in a subset | Elasticsearch `significant_terms` aggregation |
| search as an evolving sequence of selections, not one final set | Bates, *berrypicking* (1989); Marchionini, *exploratory search* (2006) |
| growing a query from one good hit | pearl growing (library science) |
| co-occurrence + faceted navigation as a named combination | ECO, *Entity Co-Occurrence Exploration with Faceted Navigation* (LLNL, 2010) |
| co-occurrence "pivots" inside faceted search | US11977570B2 (patent) — cited as prior art; not a blocker for internal use |

What is **not** found published, and is this project's own:

- the facet whose **value domain is the co-occurrence neighbourhood of the selection**
  (`S ↦ N(S)`), regenerated at each step — not `T` filtered, no zero-count rows, no dimmed
  options;
- the **conjunctive** neighbourhood (an item must carry the whole selection plus the
  candidate) rather than the pairwise *related tags* list;
- **one single facet** of tags whose dimension emerges from co-occurrence rather than being
  declared (no colour/brand/size split);
- the tags encode **meaning, intention and action** over a session title or a bookmark —
  the metadata model (LSI below) applied to session/bookmark archives;
- the dual grouping **Categorías | Cantidad** over a co-occurrence-faceted list, with
  text search operating inside the already-faceted list;
- the word *vecindario* as the name of the facet domain (no established term: a
  "neighborhood facet" in the industry is a geographic one).

### 1.7 Reference implementation

Logseq Navigator plugin (vault facet): selecting a tag re-facets the list, chips accumulate
with `×`, text search filters inside the faceted list, and Clear releases everything.
Measured there on a vault of 573 tags: one tag → 402 notes and 244 rows of neighbourhood;
adding a second → 53 notes and 60 rows (2 selected + 58 co-occurring).

The same engine is to be applied to the **bookmarks** and **sessions** windows of this
plugin (see `docs/FILTER-ALIGNMENT.md` for the current filter alignment).

---

## 2. Lenguaje de síntesis de intencionalidad (LSI)

Session titles and bookmark descriptions are not strings here: they are **statements in a
small grammar** whose words are the axes.

```
NNN [Categoría] [Sujeto] MMM [Subcategoría] Tema
```

- **A tag is a word** — and every word does three jobs at once: *meaning* (what the thing
  is about), *intention* (what was wanted), *action* (what was done or is next).
- **Synthesis** — the canonical title is rebuilt from those tags; the original text is the
  description, not the identity. The axes (`iq0…iq9`) are the slots of the grammar.
- **FVC is how that language is navigated**: co-occurrence is the grammar's collocation —
  which words go together in practice — so the facet is the dictionary of what can follow.

| Term | Role |
|---|---|
| LSI | the language: what the tags mean and how the title is synthesized from them |
| FVC | the technique: how that language is navigated and filtered without a 400-row list |

---

## 3. Naming rules this name follows

1. **Describe the mechanism, not a metaphor or a goal.** "Umbrella" stays a nickname; a
   metaphor does not say how anything works. "Vecindario" does: it is `N(S)`.
2. **Every claim is testable.** `N(S)` and `c_S(t)` are computable; the three lemmas can be
   checked against the data.
3. **Say nothing that is not implemented.** No "semantic", no "intelligent", no "AI", no
   "recommender" until there is one.
4. **Do not use a word that already means the opposite elsewhere.** That is why "inclusive"
   was dropped: in the industry it means OR.
5. **Search for collisions before presenting it as new.** The words appear in ECO (2010)
   and in US11977570B2; the combination described in 1.6 is what is claimed, no more.
6. **A name is not filed anywhere.** There is no registry for algorithm names: it is fixed by
   the documented use (this file, the commit history) — a Zenodo/arXiv note would add a
   citable date if ever needed; a trademark is a commercial matter, not a technical one.

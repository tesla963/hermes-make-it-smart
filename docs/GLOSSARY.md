# Glossary — the two names

Two different things carry two different names. Keeping them apart is what stops the
documentation (and the catalog reviewer) from reading a claim into a word that is not there.

| Concept | Español (canonical) | English (descriptive) | Abbrev. | Never call it |
|---|---|---|---|---|
| the navigation / filter technique | **Facetado inclusivo por co-ocurrencia** | inclusive co-occurrence faceting | **FIC** | "semantic search", "AI filter", "recommender", "smart search" |
| the tag language it navigates | **Lenguaje de síntesis de intencionalidad** | intentionality-synthesis language | **LSI** | "folksonomy", "keywords", "tags" (alone) |
| the working metaphor (chat / UI only) | **paraguas** | umbrella | — | never as the technical name |

The **abbreviation is for code and chat only**; in prose the full Spanish name is written
out. Acronyms collide (FIC/ICF/ECO all exist somewhere), the full phrase does not.

---

## 1. Facetado inclusivo por co-ocurrencia (FIC)

**Definition.** A faceted navigation over an archive whose items carry several tags, in
which the list of tag values is **regenerated from the co-occurring tags of the current
selection** instead of being filtered from the global vocabulary, and every value carries
its count **inside the current set**.

### 1.1 The three mechanical rules

1. **The facet is rebuilt, not filtered.** Selecting a tag replaces the list with the tags
   that co-occur with it in at least one item. A tag that does not co-occur is not shown
   dimmed, not shown at zero — it is not in the list.
2. **Counts are always inside the current set.** Each row says how many items the
   selection would have if that tag were added next. This is the property that removes the
   "I clicked and got zero" dead end.
3. **Intersection applies to the result set, not to the navigation space.** Adding a second
   tag narrows the items (AND), while the *space of tags* widens: the first click exposes a
   neighbourhood (the umbrella), the sequence narrows the items (the funnel). Both at once.

`co(A, B, S) = |{ x ∈ S : A ∈ tags(x) ∧ B ∈ tags(x) }|` — the count is a function of the
current set, so it is computable and falsifiable: a count that does not match the items is
a bug, not an interpretation.

### 1.2 What "inclusive" means here (and what it does not)

In the search industry *inclusive facet* usually means **OR** — several selected values of
one facet are unioned. **That is not what it means here** and must be said wherever the term
appears: here *inclusive* refers to the **tag space opening to the neighbourhood of the
active tag**. Result sets still intersect. Anyone reading "inclusive" as "OR" will misread
the behaviour by design.

### 1.3 What it is not

- **Not semantic.** No embedding, no language model, no vector of meaning: co-occurrence is
  a count of pairs. The meaning lives in the tags the owner assigns (see LSI), not in the
  algorithm.
- **No ranking model, no recommendation, no clustering, no graph** (yet).
- **Not a plain filter.** The filter is the effect on the result set; the technique is about
  how the vocabulary one is choosing from is regenerated.

### 1.4 Prior art (credit where it is due, honesty about what is new)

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

- the facet list **regenerated from co-occurrence** (not filtered from the global vocabulary,
  no zero-count rows, no dimmed options);
- **one single facet** of tags whose dimension emerges from co-occurrence rather than being
  declared (no colour/brand/size split);
- the tags encode **meaning, intention and action** over a session title or a bookmark —
  the metadata model (LSI below) applied to session/bookmark archives;
- the dual grouping **Categorías | Cantidad** over a co-occurrence-faceted list, with
  text search operating inside the already-faceted list.

### 1.5 Reference implementation

Logseq Navigator plugin (vault facet): selecting a tag re-facets the list, chips accumulate
with `×`, text search filters inside the faceted list, and Clear releases everything.
Measured there on a vault of 573 tags: one tag → 402 notes and 243 co-occurring tags;
adding a second → 53 notes and a list of 60 tags (2 selected + 58 co-occurring).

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
- **FIC is how that language is navigated**: co-occurrence is the grammar's collocation —
  which words go together in practice — so the facet is the dictionary of what can follow.

| Term | Role |
|---|---|
| LSI | the language: what the tags mean and how the title is synthesized from them |
| FIC | the technique: how that language is navigated and filtered without a 400-row list |

---

## 3. Naming rules this name follows

1. **Describe the mechanism, not a metaphor or a goal.** "Umbrella" stays a nickname; a
   metaphor does not say how anything works.
2. **Every claim is testable.** Co-occurrence is a countable function; the counts can be
   checked against the items.
3. **Say nothing that is not implemented.** No "semantic", no "intelligent", no "AI", no
   "recommender" until there is one.
4. **Redefine the ambiguous word at first use.** "Inclusive" means neighbourhood here, not OR.
5. **Search for collisions before presenting it as new.** The words appear in ECO (2010)
   and in US11977570B2; the combination described in 1.4 is what is claimed, no more.
6. **A name is not filed anywhere.** There is no registry for algorithm names: it is fixed by
   the documented use (this file, the commit history) — a Zenodo/arXiv note would add a
   citable date if ever needed; a trademark is a commercial matter, not a technical one.

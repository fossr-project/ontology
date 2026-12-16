# CLAUDE.md — FOSSR ontology network

Guide for Claude Code working in this repository. Read it together with `README.md`, which describes the modules for human readers. This file adds the conventions and decisions that are not in the README, plus the rules for working with the maintainer.

## Working with the maintainer

- The maintainer is Francesco Poggi (ISTC-CNR, ORCID 0000-0001-6577-5606). He writes in **Italian**: answer in Italian. Everything in the files (labels, comments, notes in diagrams, commit messages) is in **English**, except `@it` labels.
- Work **one point at a time**. When a task involves a modelling choice, analyse it and propose options with a recommendation, then wait for his decision before changing the ontology. Do not change the model (classes, properties, axioms, IRIs) on your own initiative, also while writing mappings: if the data do not fit the model, report it and propose a change.
- He often edits the Graffoo diagrams in yEd and then asks to check them and "acquire them as the latest version": compare them with the TTL, report every difference, and treat his version as the reference for layout.
- Give the git commands for him to run (`git add …`, `git commit -m …`) unless he asks you to commit.

## Repository layout

| File | Ontology IRI | Prefix | Content |
|---|---|---|---|
| `academics.ttl` | `https://w3id.org/fossr/onto/academic-career` | `ac:` | Scholars, positions, unit memberships, regimes, disciplinary categories, organizations (institutions, units, sites), authorship, co-authorship |
| `bibliographic-records.ttl` | `https://w3id.org/fossr/onto/bibliographic-records` | `rec:` | What data sources say: publication records, author lists, author profiles, organization profiles, venues, classifications (subjects), citation records |
| `documents.ttl` | `https://w3id.org/fossr/onto/documents` | `doc:` | Real-world documents (only `doc:Document` for now) |
| `identifiers.ttl` | `https://w3id.org/fossr/onto/identifiers` | `fid:` | Shared identifier pattern (`fid:Identifier`, `fid:hasIdentifier`, `fid:issuedBy`) |
| `alignments.ttl` | `https://w3id.org/fossr/onto/alignments` | — | Subclass/subproperty axioms from FOSSR terms to ORG, FOAF, DUL; imports all the modules |
| `academics-vocabularies.ttl` | `https://w3id.org/fossr/vocab/academics-organizations` | `orgtype:`, `uni-type-it:` | Organization types, Italian university types |
| `academics-position-types-vocabularies.ttl` | `https://w3id.org/fossr/vocab/academics` | `ptype-it:`, `ptype-epr:`, `emptype:`, `regime:` | Position types (universities, research organizations/EPR), employment types, working-time regimes |
| `academics-disciplines-vocabularies.ttl` | `https://w3id.org/fossr/vocab/academic-disciplines` | `cunarea:`, `ad2015:`, `ad2024:` | CUN areas, SSD, recruitment fields, macro-sectors, disciplinary groups (2015 and 2024) |
| `bibliographic-records-vocabularies.ttl` | `https://w3id.org/fossr/vocab/bibliographic-records` | `sdt:`, `sst:`, `src:` | Scopus document types and source types; data source `src:scopus` |
| `bibliographic-records-asjc-vocabularies.ttl` | `https://w3id.org/fossr/vocab/asjc` | `asjc:` | Elsevier ASJC: 4 subject area groups, 27 subject areas (`asjc:COMP`, notations `"COMP"` and `"17"`), 334 subject categories (`asjc:1712`, notation `"1712"`); all concepts are also `rec:Subject` |
| `identifiers-vocabularies.ttl` | `https://w3id.org/fossr/vocab/identifier-schemes` | `idscheme:` | Identifier schemes (ORCID, Scopus author ID, WoS, IRIS, DOI, Scopus ID/EID/source ID/affiliation ID, ISSN, ISBN) |
| `agents.ttl` | `https://w3id.org/fossr/data/agents` | `agent:` | Persons and organizations cited in provenance and as creators of identifier schemes |
| `catalog-v001.xml` | — | — | Maps ontology IRIs to local files (Protégé); update it for every new TTL |

Every module and most vocabularies have a Graffoo diagram with the same base name (`.graphml`, yEd). The disciplines vocabulary has none (too large).

## Modelling principles (decided — do not change without asking)

1. **Records vs. real-world entities.** `rec:` describes what each source says, with its own structure and errors. `ac:` and `doc:` describe the real entities, verified and integrated from all sources. The academic-career module does not depend on `rec:`; the properties linking records to entities are defined in bibliographic-records.
2. **Record ↔ entity links.** `rec:describes` (record → entity) and its inverse `rec:isDescribedBy` are general. Use the specific subproperties:
   - `rec:isPublicationRecordOf` / `rec:hasPublicationRecord` (record ↔ `doc:Document`);
   - `rec:isAuthorProfileOf` / `rec:hasAuthorProfile` (profile ↔ `ac:Scholar`);
   - `rec:isOrganizationProfileOf` / `rec:hasOrganizationProfile` (profile ↔ `ac:Organization`).

   `rec:hasAttributedAuthor` / `rec:hasAttributedRecord` (record ↔ scholar) are an attribution of authorship by the source, not a description, derived through the author list. `ac:wrote` is verified authorship between real entities.
3. **Own terms, external terms only in alignments.** Domain terms used in the data are FOSSR terms. External terms used only in the schema (superclasses, superproperties) appear only in `alignments.ttl`, with `rdfs:subClassOf` / `rdfs:subPropertyOf` (no equivalences for now). Standard vocabularies for structure and metadata are used directly: SKOS, Dublin Core, DCTERMS, PRISM, FOAF for agents. In the diagrams, external classes of alignment axioms are grey; external classes that correspond to FOSSR classes are not drawn.
4. **No axioms on other people's terms.** External terms are declared (`x a owl:Class .`), never imported and never given domains, ranges or superclasses.
5. **Positions.** An `ac:Position` is continuous service of a scholar at an institution with one position type and one employment type. A change of institution, position type or employment type starts a new position. Positions of a scholar can overlap (e.g. CNR and a university); the Sequence pattern was considered and rejected for this reason. Home units and secondments are `ac:UnitMembership` with their own dates; working-time regimes are `ac:RegimePeriod`. The employee number (matricola) is `ac:employeeNumber` on the position.
6. **Dates.** `ac:startDate` / `ac:endDate` with variable precision (`xsd:gYear`, `xsd:gYearMonth`, `xsd:date`), as known. `ac:isOngoing true` for positions still in progress. An unknown end date is not the same as an ongoing position.
7. **Identifiers.** An identifier is a `fid:Identifier`: a SKOS concept of its scheme (`skos:inScheme idscheme:…`), with the value as `skos:notation` in bare form (ORCID without `https://orcid.org/`, DOI without `https://doi.org/`). Entities link to it with `fid:hasIdentifier`; records with `rec:hasIdentifier` (subproperty: identifier as stated by the source). IRIS: a single scheme `idscheme:iris`; each IRIS ID has `fid:issuedBy` (the university). Identifier nodes are shared, with deterministic IRIs (below).
8. **Co-authorship.** `ac:CoAuthorshipRelation` is **not materialised** when generating the knowledge graph: it is derived on demand from `ac:wrote` with SPARQL.
9. **Property chains** (`rec:hasAttributedAuthor`, `rec:isAuthoredByProfile`, …) are derived: materialise them at import time when no reasoner is used.
10. **Classification of records.** `rec:hasClassification` (record → `skos:Concept`) is the generic property for any classification a source assigns to a record; specific subproperties: `rec:hasSubject` (→ `rec:Subject`), `rec:hasPublicationType`, `rec:hasVenueType`, `rec:hasOrganizationType`. Scopus subjects are ASJC categories: ASJC classifies the source (journal, series, proceedings) and Scopus repeats it in each record; link the most specific category (4-digit code) and do not materialise the areas, which are derivable with `skos:broader`. No `ASJCSubject` subclass: the scheme is given by `skos:inScheme`. Codes `XX00` are categories ("General …"), not areas.
11. **Citations.** Citation counts are snapshots: `rec:PublicationRecord` `rec:hasCitationRecord` `rec:CitationRecord` (a `rec:Record`, with `rec:extractedFrom` and `rec:retrievedAt`; a new one at each extraction). The total is `rec:citedByCount` on the citation record; yearly counts are `rec:YearlyCitationCount` nodes (`rec:hasYearlyCitationCount`, with `rec:citationYear` as `xsd:gYear` and `rec:citationCount`). Years to record: from the first year with citations, or the publication year if earlier, up to the year of extraction, including zeros; omit the other years of the export window. The yearly counts must sum to the total. `rec:retrievedAt` is `xsd:date` or `xsd:dateTime`.
12. **Provenance (light).** Vocabularies and schemes: `dct:creator` = the agent that conceived the classification, `dct:source` = the document. Ontology files: `dct:creator` = the maintainer's ORCID, `dct:publisher` = `agent:fossr`, `agent:istc-cnr`. Records: `rec:extractedFrom` (e.g. `src:scopus`) and `rec:retrievedAt`.

## IRI conventions for data

Decided:

| Entity | IRI |
|---|---|
| Identifier | `https://w3id.org/fossr/data/identifier/{scheme}/{value}`; for schemes with several issuers (IRIS): `…/{scheme}/{issuer}/{value}` |
| Agent (provenance) | `https://w3id.org/fossr/data/agent/{name}` |
| Data source | `https://w3id.org/fossr/data/datasource/{name}` (e.g. `src:scopus`) |

**Not yet decided** for scholars, positions, unit memberships, organizations, documents, records, author and organization profiles, venues. Propose a scheme under `https://w3id.org/fossr/data/` (e.g. `scholar/{id}`, `record/scopus/{eid}`, `author-profile/scopus/{author-id}`) and agree it before writing mappings. Principles: deterministic IRIs from stable source identifiers, so that re-running the pipeline gives the same IRIs. Never use personal names in IRIs.

## Open decisions (they change IRIs: ask before assuming)

- **Namespace**: modules use `https://w3id.org/fossr/onto/…`; the FOSSR BDI ontology uses `https://w3id.org/fossr/ontology/…`. To be aligned before publishing.
- **Name of `ac:Position`**: keep it (as `vivo:Position`) or rename it (e.g. `ac:Appointment`). Postponed.
- Possible alignment of `fid:Identifier` to OntoPiA `CLV:Identifier`; possible `owl:equivalentClass` for `ac:OrganizationalUnit`.

## Knowledge graph population (current task)

Input: about 5000 Scopus article records and about 150 CNR employees.

- **Personal data.** Staff data are personal data: keep raw input files out of git (e.g. `data/raw/` in `.gitignore`) unless the maintainer says otherwise. Do not print personal data in commit messages or docs.
- **RML where possible.** Use RML (or YARRRML) for the mechanical mapping: Scopus records → `rec:` (publication records, author lists with `rec:AuthorItem`/`rec:index`, author profiles, stated names and affiliations, venues, types from `sdt:`/`sst:`, identifiers); staff data → `ac:Scholar`, `ac:Position`, `ac:UnitMembership`, organizations. Suggested engine: Morph-KGC (Python, `pip install morph-kgc`); RMLMapper (Java) is an alternative. Keep mappings in a dedicated folder (e.g. `mappings/`).
- **Not in RML**: value normalisation that RML cannot express cleanly, linking source profiles to scholars (disambiguation), creating verified `doc:Document` and `ac:wrote`, materialising property chains. Do these as SPARQL CONSTRUCT or Python steps after RML, and document the pipeline order.
- **Scopus citation exports**: the record `_id` is a string with leading zeros (e.g. `'0000049022'`): never read it as a number. The export window may include years before publication and after the export date: apply principle 11.
- Validate the output: Turtle syntax, every class and property used must exist in the modules or vocabularies, vocabulary concepts must exist (e.g. a position type must be a concept of `ptype-it:` or `ptype-epr:`). SHACL shapes are planned but not written yet.

## Checks before handing over changes to the ontology

- Every TTL parses (e.g. with rdflib) and declares the external terms it uses.
- Each module TTL and its `.graphml` are coherent edge by edge: every class, property, subclass axiom and domain/range drawn in the diagram is in the TTL (module plus `alignments.ttl` for grey classes), and vice versa. Known accepted differences: ORG/SKOS reference edges, `rdfs:label` on `rec:ListItem`, the union domain of `rec:hasName`; inverse properties are not always drawn.
- Update `owl:versionInfo` (version and date) of every changed file, `README.md` when modules, vocabularies or principles change, and `catalog-v001.xml` for new files.

## Pending work (not started)

SHACL shapes (including: yearly citation counts sum to `rec:citedByCount`, one `rec:YearlyCitationCount` per year per citation record); documents module (verified documents, DOIs, real venues); PhD module; missing `dct:source` for EPR, regimes and Scopus schemes; for the ontology paper (Journal of Web Semantics, eXtreme Design): user stories, competency questions with OWLUnit tests, `design-decisions.md` with rejected alternatives.

# 🎓 Pakistan HEC Universities — Knowledge Graph

> A domain-specific semantic knowledge graph of 200+ HEC-accredited universities in Pakistan, built using OWL ontology design, RDFLib conversion, GraphDB deployment, and DBpedia interlinking.

**Course:** AI-3001 Knowledge Representation and Reasoning | Fall 2025
**FAST-NUCES Islamabad | Department: AI-5B**


## 📌 Project Overview

Information about Pakistani universities — chartering authorities, recognition status, campuses, distance education modalities — is scattered across unstructured web pages and spreadsheets. This project addresses that gap by building a **structured, machine-interpretable knowledge graph** that:

- Models 200+ HEC-accredited universities as RDF/OWL individuals
- Enables **multi-hop SPARQL reasoning** across geographic, categorical, and institutional relationships
- Links to **DBpedia** via `owl:sameAs` for semantic interoperability
- Demonstrates **OWL reasoning** using intersection, union, complement, and cardinality class axioms
- Is deployed and queried on **GraphDB**

---

## 📁 Repository Structure

```
PakUni-KG/
│
├── ontology_noIndividuals.ttl       # TBox only — class definitions, properties, axioms
├── ontology_withIndividuals.ttl     # TBox + ABox — full ontology with 10 annotated individuals
├── dataset_converted.ttl            # Full RDF knowledge graph (200+ universities)
├── CQ_SPARQL_Queries.rq             # All 20+ SPARQL competency queries
├── catalog-v001.xml                 # Protégé catalog file
├── Report.pdf                       # Full project report
└── README.md
```

---

## 🧠 Ontology Design

### Class Hierarchy (20+ Classes)

**Core Classes**
- `University`, `Campus`, `CharteringAuthority`

**Geographic Classes**
- `City`, `Province` *(enumeration)*

**Categorization Classes**
- `CategoryType` — General, ArtsDesign, EngineeringTechnology, AgricultureVeterinary, Medical
- `Sector` — Public / Private
- `RecognitionStatus` — YesStatus / NoStatus
- `DistanceEducationStatus` — DistanceYes / DistanceNo

**Support Classes**
- `GISLocation`, `MapLocation`, `Website`, `ContactInformation`, `EstablishmentEvent`

### Logical Class Constructs

| Class | Definition |
|-------|-----------|
| `PublicUniversity` | University ⊓ (hasSector = Public) |
| `PrivateUniversity` | University ⊓ (hasSector = Private) |
| `RecognizedUniversity` | University ⊓ (hasRecognitionStatus = YesStatus) |
| `NonRecognizedUniversity` | University ⊓ ¬RecognizedUniversity |
| `DistanceEducationUniversity` | University ⊓ (hasDistanceStatus = DistanceYes) |
| `NonDistanceUniversity` | University ⊓ ¬DistanceEducationUniversity |
| `MultiCampusUniversity` | University ⊓ (hasCampus ≥ 2) |
| `FlexibleLearningUniversity` | DistanceEducationUniversity ⊔ NonDistanceUniversity |
| `PublicGeneralUniversity` | PublicUniversity ⊓ (hasCategoryType = General) |

### Object Properties (7+)

| Property | Domain → Range | Characteristic |
|----------|---------------|----------------|
| `locatedInCity` | University → City | — |
| `locatedInProvince` | City → Province | Range restriction |
| `hasSector` | University → Sector | **Functional** |
| `charteredBy` | University → CharteringAuthority | **Inverse Functional** |
| `hasCampus` | University → Campus | Cardinality reasoning |
| `hasRecognitionStatus` | University → RecognitionStatus | — |
| `hasDistanceStatus` | University → DistanceEducationStatus | — |

### Datatype Properties (7+)
`universityName`, `contactPhone`, `latitude`, `longitude`, `mapURL`, `websiteURL`, `establishedYear`

---

## 📊 Dataset

- **Source:** Publicly available HEC university dataset (CSV)
- **Coverage:** 200+ Pakistani universities
- **Attributes:** University name, province, city, sector, category, recognition status, chartered by, campuses, website, established year, GIS coordinates, Google Maps URL

### CSV → Ontology Mapping

| CSV Column | Ontology Class | Property |
|------------|---------------|----------|
| University Name | `ex:University` | `ex:universityName` |
| Sector | `ex:Sector` | `ex:hasSector` |
| Province | `ex:Province` | via `ex:locatedInProvince` |
| City | `ex:City` | `ex:locatedInCity` |
| Campuses | `ex:Campus` | `ex:hasCampus` |
| Chartered By | `ex:CharteringAuthority` | `ex:charteredBy` |
| Latitude/Longitude | `ex:GISLocation` | `ex:latitude`, `ex:longitude` |
| Website | `ex:Website` | `ex:websiteURL` |
| Established Since | `ex:EstablishmentEvent` | `ex:establishedYear` |

---

## 🔍 Competency Questions & SPARQL Results (Sample)

| # | Question | Result |
|---|----------|--------|
| CQ1 | Universities in Sindh | 78 universities |
| CQ2 | Universities with >1 campus | 42 universities |
| CQ3 | Distance education universities | Allama Iqbal Open University |
| CQ17 | Province with most recognized universities | Punjab (96) |
| CQ18 | Largest category type | General (232 universities) |
| CQ14 | Universities established before 2000 | 45 universities |
| CQ15 | Universities NOT offering distance education | 265 universities |

All 20+ queries are in `CQ_SPARQL_Queries.rq`.

---

## 🔗 External Linking (DBpedia)

Provinces, major cities, and universities are linked via `owl:sameAs`:

```turtle
ex:Punjab    owl:sameAs <http://dbpedia.org/resource/Punjab> .
ex:Sindh     owl:sameAs <http://dbpedia.org/resource/Sindh> .
ex:Karachi   owl:sameAs <http://dbpedia.org/resource/Karachi> .
ex:Islamabad owl:sameAs <http://dbpedia.org/resource/Islamabad> .
```

This enables **federated SPARQL queries** combining our KG with DBpedia's demographic and geographic data.

---

## ⚙️ Requirements & Setup

```bash
pip install rdflib pandas
```

### Run RDF Conversion
```bash
python rdf_converter.py   # generates dataset_converted.ttl
```

### Load into GraphDB
1. Open GraphDB → Create new repository
2. Import `ontology_withIndividuals.ttl`
3. Import `dataset_converted.ttl`
4. Run queries from `CQ_SPARQL_Queries.rq` in the SPARQL editor

### Run a Sample Query
```sparql
PREFIX ex: <http://example.org/university-ontology#>

SELECT ?u WHERE {
  ?u a ex:MultiCampusUniversity .
}
```

---

## 🔬 Novelty

Existing knowledge graphs like DBpedia and Wikidata have significant gaps for Pakistani universities:
- Many post-2020 universities have **no DBpedia page**
- Recognition status and distance education fields are **missing or inconsistent**
- Properties like `charteredBy`, `hasCategoryType`, and `locatedInCity → locatedInProvince` chains **do not exist**

This project fills those gaps with a formally defined, reasoning-capable OWL ontology.

---

## 📄 Report

Full methodology, ontology design decisions, SPARQL results, GraphDB visualizations, and reflections are in [`Report.pdf`](./Report.pdf).

---

> *AI-3001 KRR Course Project | Fall 2025 | FAST-NUCES Islamabad*

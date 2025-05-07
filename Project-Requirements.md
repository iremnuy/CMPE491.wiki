## Introduction

### Purpose
The Turkish parliament ontology and Semantic Browser modules in the Turkish Parliament Texts Analysis project aim to enable structured, semantic exploration of parliamentary records using linked data principles and natural language processing.

### Scope
The ontology and the semantic browser modules should cover entities, speeches, people, events, historical affiliations, bills, legislative terms and should account for structural changes in the parliament. For these modules, the scope is limited to Turkish parliament transcripts published officially from TBMM and data enrichment methods like Wikidata and Wikipedia.

## Functional Requirements
### 1. Ontology
- 1.1. The system shall include core ontology classes including Person, Event, Affiliation, Location, Bill, Organization, Speech, LegislativeTerm. (Will be extended)
- 1.2. The system shall model current and temporal relationships such as memberOf, represents, hasAffiliation, servedIn, proposedIn, and proposedBy. (Will be extended)
- 1.3. The system shall include properties for each class mentioned in the [data structure](https://github.com/iremnuy/CMPE491/wiki/Data-Structure).
- 1.4. The system shall export the ontology in RDF format.
- 1.5. The ontology shall be editable and viewable using tools such as Jena Fuseki or GraphDB.

### 2. Ontology Population & Entity Linking
- 2.1. The system shall extract entities from parliamentary texts that follow the [data structure (https://github.com/iremnuy/CMPE491/wiki/Data-Structure) using Named Entity Recognition (NER).
- 2.2. The system shall perform aliasing to overcome OCR errors.
- 2.3. The system shall perform exploratory data analysis, including entity analysis and tf-idf analysis.
- 2.4. The system shall link extracted entities to corresponding entries in Wikidata and Wikipedia.
- 2.5. The system shall store linked entities within the ontology.

### 3. Semantic Browser
- 3.1. The system shall provide a web interface for browsing entities in the ontology.
- 3.2. The browser shall allow users to filter and search. 
- 3.3. The system shall display a view for each entity with semantic connections.
- 3.5. The system shall support time-based navigation across decades and legislative terms.

## Non-Functional Requirements

### 4. Performance
- 4.1. The system shall support queries with a maximum response time of 2-3 seconds.
- 4.2. The system shall be able to store and fetch 50,000+ entities.

### 5. Usability
- 5.1. The system shall be easy to navigate, include tooltips and help sections to guide new users.

### 6. Up-to-Dateness
- 6.1. The semantic browser shall always reflect the latest ontology population with the latest published transcript of TBMM.






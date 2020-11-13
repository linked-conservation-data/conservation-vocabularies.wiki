# Hosting vocabularies in LCD
This section of the guidelines are for vocabulary maintainers who do not have the resources to publish their vocabularies online as SKOS / Linked Data. This could be maintainers who have produced a vocabulary for their organisation, e.g. in a text document, but do not have access to a web-server, or relevant technical expertise and support to convert it into an encoding/structure that can be used for Linked Data. The following sections outline the tasks required to do so depending on the type of vocabulary processed. 

## Deciding on meaning

### Applies to

This process applies to [word-lists](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.2trak6tz7dds).

### Purpose

To clarify the context within which terms should be used, especially when they are ambiguous.

### How

This requires a survey of the records produced with the word-list to confirm how the terms are used in practice. This includes writing a (short) description of the meaning of the term. This description is known as ‘scope note’. This is not meant to be an accurate definition, but clear enough to encapsulate the overall concept. For a term that has been used to mean different things in different records (polysemy), a copy of the term for each meaning is needed, followed by a qualifier to avoid confusion. For example ‘lining’ may refer to both the process of strengthening an object and to the component added. These two are given different entries in the AAT: [lining (process)](http://vocab.getty.edu/page/aat/300162124) and [lining (material)](http://vocab.getty.edu/page/aat/300227846), (also see section [Terms with multiple concepts](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.ev1p0of5u4wp)). 

### Output

A list of terms with unique labels and associated scope notes where necessary. This is broadly the case for the Painting Conservation Glossary from the Smithsonian Conservation Institute available [here](https://www.si.edu/mci/english/learn_more/taking_care/painting_glossary.html).

## Encoding records

### Applies to

This process is required for vocabularies held in formats which cannot be processed easily by software to separate labels, scope notes and relationships, to find relevant terms, or to distinguish conflicting uses. Typically this includes vocabularies in print or typeset in PDF files. It may also include vocabularies in text which is partially or inconsistently tagged in wiki-type websites. It may also include vocabularies in text which rely on the textual narrative to communicate labels, scope notes and relationships. Another obstacle of formats which cannot be processed easily may be the fact that terms and concepts are dispersed across documents or resources and their grouping cannot be done automatically.

### Purpose

1. To separate vocabulary information into labels, scope notes and relationships
2. To produce a consistent list of relevant concepts with their associated labels, scope notes and related concepts

### How

Methods depend on the format. A simple but time-consuming method is transcribing text into a spreadsheet or database form by hand.

More complex methods may require [scraping websites](https://en.wikipedia.org/wiki/Web_scraping) and automatically identifying tagged text of interest. The process involves writing a script to load webpages holding vocabulary information, extracting it and storing it in a structured document. An example of doing this on the Smithsonian Painting Conservation Glossary using a script can be found in section: [Encoding Python script](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.rb4qdwamhbul). In other cases it may require transforming tagged text to a new structure, for example using [XSLT](https://en.wikipedia.org/wiki/XSLT) to simplify an elaborate HTML page. Tools such as [Tabula](https://tabula.technology/) can help with extracting records from a PDF file.

It is likely that the process of encoding is simplified when identifiers are used for concepts and possibly for labels. These identifiers would offer unambiguous references to concepts and labels at local level. Maintainers should consider the next section ([Producing URIs](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gbplbhy1sd1f)) before establishing local identifiers during encoding.

### Output

A computer file with structured data corresponding to the concepts, labels, scope notes and relationships of the vocabulary. For example, encoding/transforming the [webpage of the Smithsonian Painting Conservation Glossary](https://www.si.edu/mci/english/learn_more/taking_care/painting_glossary.html) could result in this table:

| concept id | term | scope note | broader concept | related concept |
| --- | --- | --- | --- | --- |
| 20 | oil | A general term from a water-insoluble viscous liquid. |  |
| 5 | drier | Any catalytic material which when added to a drying oil accelerates drying or hardening of the film. |  |
| 15 | linseed oil | The most popular drying oil used as paint medium. The medium hardens over several weeks as components of the oil polymerize to form an insoluble matrix. Driers can be added to accelerate this process. | 20 | 5 |

Or an XML file with XML elements:
```xml
<concept>
  <id>20</id>
  <term>oil</term>
  <scopeNote>A general term from a water-insoluble viscous liquid.</scopeNote>
</concept>
<concept>
  <id>5</id>
  <term>drier</term>
  <scopeNote>Any catalytic material which when added to a drying oil accelerates drying or hardening of the film.</scopeNote>
</concept>
<concept>
  <id>15</id>
  <term>linseed oil</term>
  <scopeNote>The most popular drying oil used as paint medium.  The medium hardens over several weeks as components of the oil polymerize to form an insoluble matrix. Driers can be added to accelerate this process.</scopeNote>
  <broader>20</broader>
  <related>5</related>
</concept>
```

## Producing URIs

### Applies to

This process is required for all vocabularies which do not already provide URIs (see [Vocabularies expressed in SKOS](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.akfwwdo77v1m)) for each of their concepts.

**Ideally URIs should be created and maintained long-term as described in this section by the vocabulary maintainer. If the technicalities of creating the URIs make the process too resource intensive, then contact the [LCD repository maintainers](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.1hw1b43gbh7g) for suggestions.**

### Purpose

To provide unique identifiers and unambiguous reference points for concepts at a global scope.

### How

LCD requires that a vocabulary concept has a single URI. Concepts that are updated in later versions of vocabularies should maintain the URIs from earlier versions. Updates to scope notes should not change the meaning of the concept but instead explain it in a better way. If the meaning does change, maintainers should consider creating new concepts while keeping the old ones. Using a different URI for a concept means that we are referring to a different concept. URIs used to refer to different versions of the **whole** vocabulary may change when the vocabulary is updated.

If the host organisation for the vocabulary has an existing practice for producing and maintaining URIs, then it is recommended to follow that practice. If there is no such practice then URIs should be produced as explained next.

#### URIs for vocabularies

The following patterns for URI production can be applied to any namespace. Vocabulary maintainers or host organisations can use any namespace they are committed to manage. Users can be redirected from that namespace to a location presenting information about the vocabulary if this is at a different place. In practice this means that the URIs point to one server and each one of them is then passed to another server at request. This is seamless to the end user. This redirection is beneficial because it allows another host organisation to take over the management of the vocabulary without affecting the original URIs which remain the same (persistent). The cost for this flexibility is the requirement for managing the redirection server.

If you do not want to use your own namespace or cannot afford managing the redirection server, an alternative option is using the https://w3id.org namespace. This is managed by a consortium of partners who are committed to providing persistent redirection services. Other redirection services specific for conservation may become available.

The URIs for vocabularies should look like this:

`https://w3id.org/`**vocabularyName**

and for their individual versions:

`https://w3id.org/`**vocabularyName**`/version/`**version**

Where:

**vocabularyName** is the full name or abbreviation of the vocabulary. For example, the **vocabularyName** of the Language of Bindings thesaurus is `lob`. Choosing the vocabularyName will require reviewing the [w3id repository](https://github.com/perma-id/w3id.org) for availability of the proposed name.

**version** is the identifier or name or number of the corresponding version of the vocabulary. Note that this follows `/version/` in the URI to indicate to human agents that this corresponds to a dataset.

#### URIs for concepts

The URIs for concepts should look like this:

`https://w3id.org/`**vocabularyName**`/concept/`**conceptId**

Where:

**vocabularyName** as before.

**conceptId** is the local identifier of the concept as produced during encoding (see [Encoding records](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gns7lncqftvw)). Note that this follows `/concept/` in the URI to indicate to a human agent that this corresponds to a vocabulary entry.

#### Managing w3id.org URIs

The w3id.org project offers redirection for URIs of a vocabulary. The idea is that the w3id server accepts requests to a URI, it follows redirection rules set by the vocabulary maintainer and sends the request to the server described in the redirection rule. This means that if the vocabulary concepts are held for example on LCD servers and at some point the maintainer decides to run their own server for the vocabulary, then the URIs are not affected, since the redirection rule on w3id.org can be modified to send requests to the new server. The information provided over here: https://w3id.org/ explains how to use redirection rules in the w3id.org GitHub repository. If individual web-pages/requests for the concepts of the vocabulary cannot be served, it is advised that the name of the vocabulary is submitted to w3id.org with a simple redirection for every URI to a holding page so that the address `w3id.org/`**vocabularyName** redirects to a valid page.

### Output

Producing the URIs and associating them with the concepts improves the [output](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.k8uj8syhl987) described in section [Encoding records](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gns7lncqftvw) by replacing the local identifiers of concepts with global ones (note that this also applies to links to broader and related concepts). For example, if we assign a vocabulary name ‘spg’ to the Smithsonian Painting Conservation Glossary, we have:

| concept URI | term | scope note | broader concept | related concept |
| --- | --- | --- | --- | --- |
| https://w3id.org/spg/concept/20 | oil | A general ... liquid. |  |
| https://w3id.org/spg/concept/5 | drier | Any ... the film. |  |
| https://w3id.org/spg/concept/15 | linseed oil | The most ... process. | https://w3id.org/spg/concept/20 | https://w3id.org/spg/concept/5 |

Or an XML file with tags:

```xml
<concept>
  <conceptUri>https://w3id.org/spg/concept/20</conceptUri>
  <term>oil</term>
  <scopeNote>A general term from a water-insoluble viscous liquid.</scopeNote>
</concept>
<concept>
  <conceptUri>https://w3id.org/spg/concept/5</conceptUri>
  <term>drier</term>
  <scopeNote>Any catalytic material which when added to a drying oil accelerates drying or hardening of the film.</scopeNote>
</concept>
<concept>
  <conceptUri>https://w3id.org/spg/concept/15</conceptUri>
  <term>oil</term>
  <scopeNote>The most popular drying oil used as paint medium.  The medium hardens over several weeks as components of the oil polymerize to form an insoluble matrix. Driers can be added to accelerate this process.</scopeNote>
  <broader>https://w3id.org/spg/concept/20</broader>
  <related>https://w3id.org/spg/concept/5</related>
</concept>
```

## Exporting to SKOS

### Applies to

This process applies to all vocabularies submitted to the LCD repository.

**Ideally the output from the previous section should be exported to SKOS as described in this section. If the technicalities of exporting to SKOS make the process too resource intensive, then LCD accepts submissions of tabular data from the last section’s [output](.) for upload to the LCD repository (see [How to upload to the LCD repository](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.3se5edvxcrn3)).**

### Purpose

To convert vocabulary data into a consistent SKOS syntax.

### How

This process involves taking the [output](.) as described in section [Producing URIs](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gbplbhy1sd1f) and encoding it into a format widely recognised by relevant software (a good test is to check whether it is parsable by the OWLAPI library). This could result into the [turtle](https://en.wikipedia.org/wiki/Turtle_(syntax)) syntax for encoding SKOS data using the principles of the [Resource Description Framework](https://en.wikipedia.org/wiki/Resource_Description_Framework). Software like [SKOS Play](http://labs.sparna.fr/skos-play/) can assist with transforming CSV files into SKOS turtle. Depending on availability and familiarity of tools, maintainers may choose to use alternative tools such as [3M](https://isl.ics.forth.gr/3M/) (for XML), [Karma](https://usc-isi-i2.github.io/karma/) and [STELETO](https://github.com/cbinding/STELETO). This resource may also be useful: https://www.w3.org/wiki/ConverterToRdf. A scenario illustrating conversion of CSV vocabulary data to SKOS uses this example spreadsheet with some of the Smithsonian Painting Conservation Glossary: [here](https://docs.google.com/spreadsheets/d/1RgR4zfDAIjc53Kywovpjd-TSwvDoweYldlSQtBxcSFU/edit?usp=sharing). 

### Output

To continue with the Smithsonian Painting Conservation Glossary example, the output of exporting to SKOS is the following file in turtle syntax:
```rdf
@prefix dct: <http://purl.org/dc/terms/> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix spgc: <https://w3id.org/spg/concept/> .

<https://w3id.org/spg/> a skos:ConceptScheme;
  dc:creator "Smithsonian Institution"@en;
  dct:rights <https://creativecommons.org/licenses/by/4.0/>;
  dct:title "Smithsonian Painting Conservation Glossary"@en, "Vocabulaire Smithsonien pour la restauration des peintures"@fr;
  skos:hasTopConcept spgc:20, spgc:5 .

spgc:20 a skos:Concept;
  skos:inScheme <https://w3id.org/spg/>;
  skos:narrower spgc:15;
  skos:prefLabel "huile"@fr, "oil"@en;
  skos:topConceptOf <https://w3id.org/spg/> .

spgc:15 a skos:Concept;
  skos:broader spgc:20;
  skos:inScheme <https://w3id.org/spg/>;
  skos:prefLabel "l'huile de lin"@fr, "linseed oil"@en;
  skos:related spgc:5 .

spgc:5 a skos:Concept;
  skos:inScheme <https://w3id.org/spg/>;
  skos:prefLabel "drier"@en, "siccatif"@fr;
  skos:topConceptOf <https://w3id.org/spg/> .
```

## Packaging the dataset

### Applies to

This process applies to all vocabularies submitted to the LCD repository.

**Ideally the output from the previous section should be packaged with version information as explained in this section. If the technicalities of packaging make the process too resource intensive, then the [repository maintainers](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.1hw1b43gbh7g) can help. Alternatively, provide clear versioning information and a separate LICENSE file as explained in [How to upload to the LCD repository](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.3se5edvxcrn3).**

### Purpose

To format vocabulary data as versioned datasets. This is useful because versioned vocabularies allow keeping track of updates to concepts and their links.

### How

This process involves taking the [output](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.jtih6r1cxtf4) as described in section [Exporting to SKOS](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gnudz08u80su) and assigning the version of the produced dataset. Versioning and provenance metadata should be included in the same dataset file as vocabulary data. We propose the following:

* that the vocabulary version URI (see [URIs for vocabularies](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.7vymegkw3d5w)) is used as a dataset identifier
* that the version (or other provenance) information is related to the dataset identifier using relationships provided by the [Dublin Core](https://dublincore.org/) (DC), [RDF Schema](https://www.w3.org/TR/rdf-schema/) (RDFS) and [Web Ontology Language](https://www.w3.org/TR/owl2-overview/) (OWL) schemas

A simple way to do that is to use the [TriG](https://en.wikipedia.org/wiki/TriG_(syntax)) syntax with minimal changes to the [output](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.jtih6r1cxtf4) shown in the [Exporting to SKOS](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gnudz08u80su) section.

Note that the automatic transformation of CSV to TriG using SKOSPlay does **not** produce a valid output.

### Output

The TriG encoding of the provenance information for the Smithsonian Painting Conservation Glossary should like this:

```rdf
@prefix dct: <http://purl.org/dc/terms/> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix spgc: <https://w3id.org/spg/concept/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix void: <http://rdfs.org/ns/void#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<https://w3id.org/spg/1.0> {
  <https://w3id.org/spg/1.0> a <http://rdfs.org/ns/void#Dataset> ;
    owl:versionInfo "1.0" ;
    dct:issued "2020-01-01T12:00:00Z"^^xsd:dateTime ;
    dct:rights <https://creativecommons.org/licenses/by/4.0/> ;
    dc:creator "Smithsonian Institution" ;
    dct:created "2015-01-01T12:00:00Z"^^xsd:dateTime .

  <https://w3id.org/spg/> a skos:ConceptScheme;
    dct:creator "Smithsonian Institution"@en;
    dct:rights <https://creativecommons.org/licenses/by/4.0/>;
    dct:title "Smithsonian Painting Conservation Glossary"@en, "Vocabulaire Smithsonien pour la restauration des peintures"@fr;
    skos:hasTopConcept spgc:20, spgc:5 .

  spgc:20 a skos:Concept;
    skos:inScheme <https://w3id.org/spg/>;
    skos:narrower spgc:15;
    skos:prefLabel "huile"@fr, "oil"@en;
    skos:topConceptOf <https://w3id.org/spg/> .

  spgc:15 a skos:Concept;
    skos:broader spgc:20;
    skos:inScheme <https://w3id.org/spg/>;
    skos:prefLabel "l'huile de lin"@fr, "linseed oil"@en;
    skos:related spgc:5 .

  spgc:5 a skos:Concept;
    skos:inScheme <https://w3id.org/spg/>;
    skos:prefLabel "drier"@en, "siccatif"@fr;
    skos:topConceptOf <https://w3id.org/spg/> .
}
```
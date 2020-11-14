# Aligning vocabularies for LCD

These guidelines are for vocabulary maintainers and researchers who wish to align conservation terminology across different vocabularies to facilitate joint searching of conservation records from different databases. A common scenario of alignment is the target-driven alignment where concepts are matched between two vocabularies where one is considered the source and the second the target. The first step is identifying the two vocabularies.

## Target vocabularies

### Backbone thesaurus

Vocabularies in conservation often cover terminology about the technology and condition of objects and more rarely terminology about treatment. From a knowledge organisation point of view it is good practice to separate concepts in broad categories so that records produced using these concepts can be automatically classified in broader categories. These broad categories can be considered as top concepts in hierarchies of structured vocabularies. It is important for interoperability to ensure that conservation vocabularies can a) be semantically aggregated and organized for the conservators’ needs, and b) be part of a wider universe of terminologies in humanities and cultural heritage. LCD has chosen the [Backbone thesaurus](https://www.backbonethesaurus.eu/) (BBT) as an overarching thesaurus that can accommodate vocabularies from any conservation source or other  discipline. The BBT is a generic skeleton thesaurus providing the necessary broad categories, with generic universal concepts, allowing for the conceptual subordination of the top-level concepts of the AAT (see below) and other vocabularies that might not be possible to be aligned to the AAT. By matching top concepts of vocabularies with the AAT and BBT categories we ensure interoperability with vocabularies in conservation and other fields. 

### Getty Arts & Architecture Thesaurus

LCD has chosen the [Getty Art & Architecture Thesaurus](https://www.getty.edu/research/tools/vocabularies/aat/) (AAT) as a hub for alignment of conservation terminology and we encourage vocabulary maintainers to attempt to match terms with that. By matching concepts of vocabularies to AAT concepts we ensure that the hub is a common reference point for terminology in conservation. This is also the most efficient way of matching concepts across different vocabularies.

#### Missing terms in AAT

While AAT is considered as a hub thesaurus for LCD, its coverage may not be adequate in some areas of conservation. This means that in some cases new concepts will need to be submitted for inclusion in the AAT. The LCD consortium can submit terms to the AAT on behalf of vocabulary maintainers. To initiate this process, vocabulary maintainers can upload a CSV file (see [How to upload to the LCD repository](.)) with the concept id, preferred label, scope note and proposed AAT broader term alongside a bibliographical reference of the concept being used with that label. A template file can be used for this which can be found [here](https://docs.google.com/spreadsheets/d/1vuQljPHQFpE8x7OOX7i_eI668XH3udqLIR9PXPWB1Cw/edit?usp=sharing). Independent submissions of new terms to the AAT can also be done over [here](http://vocabcontrib.getty.edu/web-form/login.aspx) (requires an account). More information about this process can be found [here](https://www.getty.edu/research/tools/vocabularies/contribute.html#quick_ref). Please note that contributing concepts to the AAT requires agreeing to the [Getty Data Contribution and License Agreement](https://www.getty.edu/research/tools/vocabularies/contribute_terms.html) in addition to the recommended [LCD licenses](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.jo2zhnjwxqdh).

#### Choosing individual vocabularies

Matching between two vocabularies directly is discouraged. In exceptional cases, when a project requires direct comparison of terminologies then this can be done. Where possible, effort for terminology matching should be directed to matching with the AAT.

### SKOS matching properties

Matching two concepts involves producing a statement linking the two in a particular way. For example, a concept from one vocabulary may be broader to a concept from another, or a concept from one vocabulary (spgc:20 [oil]) may be very similar or exactly the same as the concept from another (aat:300014254 [oil (organic material)]). SKOS formalises these links into a set of properties. In the last example this would be:

`spgc:20 skos:exactMatch aat:300014254`

The SKOS properties that vocabulary maintainers are encouraged to use for matching are described next.

#### Hierarchical properties

These include the properties `skos:broadMatch` and `skos:narrowMatch` which serve the same purpose as `skos:broader` and `skos:narrower` discussed in the section [SKOS vocabularies](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.akfwwdo77v1m), only that they apply to concepts across different vocabularies.

#### Equivalence properties

These include the properties `skos:closeMatch` and `skos:exactMatch`. Official SKOS documentation provides the following description for these properties: “A `skos:closeMatch` link indicates that two concepts are sufficiently similar that they can be used interchangeably in **some** information retrieval applications. A `skos:exactMatch` link indicates a high degree of confidence that two concepts can be used interchangeably across a wide range of information retrieval applications.” For example, when ranking results from queries, two concepts from different vocabularies linked with `skos:exactMatch` may be ranked higher than those linked with `skos:closeMatch`. The choice of equivalence property depends on the confidence level of the conservator reading the two scope notes for the concepts.

#### Associative properties

These include the `skos:relatedMatch` which can be used by a conservator who sees value in redirecting colleagues from the current concept to another which they think will be of interest. Note that `skos:related` is used between concepts in the same vocabulary whereas `skos:relatedMatch` between concepts of two different vocabularies.

## Matching

### Applies to

This task applies to vocabulary maintainers and conservators working with documentation records from multiple vocabularies.

### Purpose

To identify the concepts from different vocabularies which are the same or similar.

### How

The process can be undertaken manually on general purpose software such as spreadsheet editors (for example see the [recommended template for SKOS Play](https://docs.google.com/spreadsheets/d/10CQH8L20HLZQvLUj6vMjJ5zImUBt_Kxp7gKvh_QKjpA/edit?usp=sharing)). It can be more efficient when using specialised vocabulary matching software. This software typically accesses the two vocabularies that are being matched and asks user input on the appropriate SKOS property for the match. The LCD consortium proposes the following tools for vocabulary matching:
* [VisTA](https://vista.isl.ics.forth.gr/) allows matching individual concepts as well as hierarchies of concepts between two SKOS vocabularies. Based on versioning metadata in the vocabulary datasets, the tool allows verification of existing matches following vocabulary updates (including possible relocations of concepts in hierarchies). VisTA can handle SKOS data.
* [VMT](https://vmt.ariadne.d4science.org/vmt/vmt-app.html) allows matching individual concepts with concepts of the AAT thesaurus. VMT runs on a web browser window and can handle tabular data (CSV) as explained [here](https://vmt.ariadne.d4science.org/vmt/vmt-help.html).
* [OpenRefine](https://openrefine.org/) is a general purpose tool for managing tabular data (CSV) which includes support for automatic matching of concepts based on labels. Matching with the AAT thesaurus can be done by following instructions over [here](https://www.getty.edu/research/tools/vocabularies/obtain/openrefine.html). These require an instance of OpenRefine installed locally.

### Output

The output of this process is a separate file with the matching statements between the two vocabularies. VISTA produces matching records in SKOS TriG files which are ready to be uploaded to the LCD repository. VMT produces CSV files which can be converted to SKOS as explained in sections: [Exporting to SKOS](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.gnudz08u80su) and [Packaging SKOS](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.q7zz7gpjgy3i). Other tools may be used for this process including [SSSOM](https://github.com/OBOFoundry/SSSOM) which provides a standard for mapping across vocabularies. Nevertheless the resulting file should follow the same format.

A URI has to be created to identify the produced alignment result and may look like this: `https://w3id.org/`**vocab**`/align/`**local_vocabularyName**`-to-`**remote_vocabularyName**`/version`


**Ideally the output from matching should be submitted as a SKOS TriG syntax file as explained next. If the technicalities of producing such file make the process too resource intensive, then tabular data in the form of a CSV file can be submitted (see [Uploading to LCD](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.3se5edvxcrn3)).**

For the above example the TriG syntax may look like this:

```trig
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dct: <http://purl.org/dc/terms/> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix spg: <https://w3id.org/spg/> .
@prefix spgc: <https://w3id.org/spg/concept/> .
@prefix aat: <http://vocab.getty.edu/aat/> .

<https://w3id.org/spg/align/spg-to-aat/1> {

  <https://w3id.org/spg/align/spg-to-aat/1> 
    dct:identifier "trig-example-1" ;
    dc:creator "Ceri";
    dc:subject "alignment";
    dct:created "2020-05-05T12:00:00.000+01:00"^^xsd:dateTime ;
    dct:description "Example mappings (1) in TriG format"@en .    

  spgc:20 skos:exactMatch aat:300014254 .
  spgc:15 skos:exactMatch aat:300014292 .
  spgc:5 skos:closeMatch aat:300014732 .

}
```
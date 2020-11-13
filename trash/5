# Types of vocabularies

This section outlines the types of vocabularies considered in LCD. Different processes are required for each type in order to be shared effectively through the LCD repository. In sections [Hosting vocabularies](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.2ewl9a8hhzfd) in LCD and [Aligning vocabularies](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.wuh2h86outkz) for LCD, the described processes refer to one or more of these types. They are listed here in order of increasing complexity of structure. The structure of each type can be produced by building upon the previous one. More complexity of a vocabulary does not necessarily mean better quality, but in general it leads to easier use of vocabulary data. These types are illustrated in a figure at the end of this section (figure 1). Lists are used for looking up terms when filling in conservation records. Glossaries are used when audiences looking up the vocabularies have different contextual understandings and therefore a word on its own does not necessarily convey the required meaning. Thesauri are used for large vocabularies which are difficult to browse alphabetically especially when the sought term is not known. Thesauri provide extra ways of navigating terms in addition to alphabetical order, such as terms hierarchies and related terms (“see also”). For a thorough explanation please refer [here](https://nkos.slis.kent.edu/KOS_taxonomy.htm).

## Lists

This primarily includes plain lists of terms (word-lists), without definitions/descriptions, which are used as lookup lists or options in structured records, e.g. as database lookup fields or tick-boxes in survey forms. They do not always consist of terms, they could also include other sequences of symbols (for example, drawing patterns for marking condition on photographs of objects). These lists are often local in scope, i.e. they apply to institutions or conservation labs.

A word-list does not indicate whether some terms are more general than others. For example, the term ‘oil’ is more general than the term ‘linseed oil’ since linseed oil is a specific type of oil. In a word-list there is no way of indicating this relationship between the two terms.

## Glossaries

This includes word-lists with unambiguous descriptions for the use of a term. Sometimes these descriptions are called ‘scope notes’. These word-lists may include 'used for' notes to document synonymous terms that are used elsewhere. To make this possible, a crucial distinction needs to be made between the **concept** that the scope note describes and the **term** used to refer to that concept. The same concept can be represented by multiple terms, for example the concept (from the [AAT](http://www.getty.edu/vow/AATFullDisplay?find=oil&logic=AND&note=&subjectid=300014254) ) of “any greasy substance that is liquid at room temperature and insoluble in water”, can be referred to by the terms: ‘oil’, ‘huile’ and ‘έλαιο’. These terms are also called ‘**labels**’ of the concept. Separating the concept from its terms/labels allows control of synonyms and equivalent terms. Note that in other documents discussing terminology, ‘term’ may be used instead of ‘concept’ but this is not the case in this document.

## Thesauri

This includes glossaries which also feature standardised relationships between concepts. There may be different types of relationships in a thesaurus. Those more relevant to conservation thesauri are:

* hierarchical relationships
    * broader/narrower: the relationship between a parent and child concept which indicates that the parent concept is more general (broader) and that the child concept is more specific (narrower). Concepts in a thesaurus are more general near the top of the hierarchy and become more specific further down each branch. For example, in bookbinding a ‘Byzantine endband’ is a specific type of ‘endband’ (broader relationship).
    * whole-part: the relationship between a parent and child concept which indicates that things described with the child concept are parts of things described with the parent concept. For example, again in bookbinding an ‘endband core’ is a component/part of an ‘endband’ (broader partitive relationship).
* associative relationships
    * related: the relationship between two concepts which indicates relevance. For example, the concept ‘endband core’ may be related to the concept ‘leather’ since leather is often a material used for endband cores. Note that ‘leather’ is not a specific type of ‘endband’ and it is also not a part of an endband - it only signifies the relevant concept of the material that can be used to produce the endband and other binding components.

Thesauri ideally keep the types of these relationships consistent, for example they do not mix broader with broader-partitive in the same hierarchy, or they do not use related and broader interchangeably.

![Increasing complexity from lists to thesauri](media/list-glossary-thesaurus-477853673.png)

Figure 1: Increasing complexity of structure in vocabularies. Note the separation of concepts and labels in glossaries and the additional links between concepts in thesauri.

## Vocabularies expressed in SKOS

The [Simple Knowledge Organisation System](https://www.w3.org/TR/2009/NOTE-skos-primer-20090818/) (SKOS) is recommended by the [W3C](https://www.w3.org/) for publishing vocabularies online and has been widely adopted. Such adoption means that there is a wealth of tools able to handle SKOS data. SKOS vocabularies feature [Uniform Resource Identifiers](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) (URIs) for each concept. A URI provides a unique reference to a concept in a uniquely identified domain (referred to as a [namespace](https://en.wikipedia.org/wiki/Namespace)). For example, the concept ‘endbands’ as defined in the Language of Bindings thesaurus is uniquely identified as concept/2370 in the namespace https://w3id.org/lob/ and therefore it can be identified globally here: https://w3id.org/lob/concept/2370. In practical terms, this means that every concept of the vocabulary can be mapped to a web-address unique to that concept. However, the existence of a webpage for a concept is not required as long as the URI is unique and reserved for the concept. URIs perform an identical function to the [Internationalised Resource Identifiers](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier) (IRIs) but the latter also permit non-[ASCII](https://en.wikipedia.org/wiki/ASCII) characters which allows Greek, Chinese, Cyrillic, etc. characters to be used in the identifier.

SKOS also formalises relationships between concepts and relationships between concepts and lexical labels, such as:

* `skos:prefLabel`, which links a concept with its preferred label
* `skos:altLabel`, which links a concept with additional non-preferred labels
* `skos:scopeNote`, which links a concept with its description text
* `skos:broader` and `skos:narrower`, which allow establishing structured hierarchies of concepts
* `skos:related`, which links a concept to a related concept

A full list of relationships formalised by SKOS can be found here: https://www.w3.org/TR/2009/REC-skos-reference-20090818/#vocab.

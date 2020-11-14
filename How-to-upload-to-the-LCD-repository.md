# How to upload to the LCD repository

## Accepted formats

LCD should ideally hold SKOS files (preferably using the TriG syntax). If producing such files is technically too demanding, then tabular data in CSV format can be used instead. [LCD repository maintainers](.) will undertake the task of converting CSV files to SKOS TriG files.

### CSV templates

A good starting point for producing vocabularies in CSV is [this template](https://docs.google.com/spreadsheets/d/1RgR4zfDAIjc53Kywovpjd-TSwvDoweYldlSQtBxcSFU/edit?usp=sharing).
A good starting point for suggesting concepts to be submitted to the AAT is [this template](https://drive.google.com/open?id=1vuQljPHQFpE8x7OOX7i_eI668XH3udqLIR9PXPWB1Cw).
A good starting point for producing matches across vocabularies in CSV is [this template](https://docs.google.com/spreadsheets/d/10CQH8L20HLZQvLUj6vMjJ5zImUBt_Kxp7gKvh_QKjpA/edit?usp=sharing).

## SKOS Validation

If SKOS is submitted then before uploading any files to the LCD repository validation with a suitable SKOS validator is advised, for example: http://labs.sparna.fr/skos-testing-tool/ or directly with https://github.com/cmader/qSKOS/. The uploaded data should pass the following tests:

* anr: [ambiguous notation reference](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Ambiguous_Notation_References)
* chr: [Cyclic Hierarchical Relations](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Cyclic_Hierarchical_Relations)
* dlv: [Disjoint Labels Violation](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Disjoint_Labels_Violation)
* husv: [HTTP URI Scheme Violation](https://github.com/cmader/qSKOS/wiki/Quality-Issues#HTTP_URI_Scheme_Violation)
* ipl: [Inconsistent Preferred Labels](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Inconsistent_Preferred_Labels)
* ml: [Missing Labels](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Missing_Labels)
* oilt: [Omitted or Invalid Language Tags](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Omitted_or_Invalid_Language_Tags)
* ol: [Overlapping Labels](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Overlapping_Labels)
* uc: [Undocumented Concepts](https://github.com/cmader/qSKOS/wiki/Quality-Issues#Undocumented_Concepts)

## LCD repository

**If the technicalities of uploading data to the LCD repository makes the process too resource intensive, then files can be emailed to one of the [LCD repository maintainers]().**

Uploading files with encoded vocabularies or alignment data to the LCD repository requires the following procedure:

1. Forking the [LCD vocabulary repository on Github](https://github.com/linked-conservation-data/conservation-vocabularies). More information on forking GitHub repositories can be found [here](https://help.github.com/en/github/getting-started-with-github/fork-a-repo). This will create a copy of the LCD repository.
2. Adding contact information and brief context in a README file as explained [here](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/about-readmes). 
3. Creating the required folders for the vocabulary and alignment files and uploading them to the forked repository.
4. Submitting a pull request for changes from the forked repository to the LCD repository as explained [here](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/proposing-changes-to-your-work-with-pull-requests).
5. The proposed changes (i.e. the newly uploaded files) are reviewed by the LCD repository maintainers and they are either approved or rejected with comments.

## Possible filenames

The following types of files with their associated naming conventions and formats can be submitted to the LCD repository:

Vocabulary files:

* `./vocabs/`**vocabularyName**`/`**vocabularyName-version**`.trig`
* `./vocabs/`**vocabularyName**`/`**vocabularyName-version**`.ttl`
* `./vocabs/`**vocabularyName**`/`**vocabularyName-version**`.csv`

Terms to submit to the AAT:

`./aat/`**vocabularyName**`/`**vocabularyName**`-`**version**`--aat-submit.csv`

Matching files:

* `./align/`**local_vocabularyName**`--`**remote_vocabularyName**`/`**local_vocabularyName**`-`**version**`--`**remote_vocabularyName**`-`**version**`.trig`
* `./align/`**local_vocabularyName**`--`**remote_vocabularyName**`/`**local_vocabularyName**`-`**version**`--`**remote_vocabularyName**`-`**version**`.ttl`
* `./align/`**local_vocabularyName**`--`**remote_vocabularyName**`/`**local_vocabularyName**`-`**version**`--`**remote_vocabularyName**`-`**version**`.csv`

## Constraints of use

Vocabularies should be available for use as explained in [License](https://docs.google.com/document/d/1XyRQ9jq-M7nu2_y2EH6aU_ay9YlUW76u4cG_1WEhFIw/edit?ts=5eb328f6#heading=h.jo2zhnjwxqdh). The way that a vocabulary is shared depends on the format used. For turtle and CSV files a separate file should be uploaded over here:

`./vocabs/`**vocabularyName**`/LICENSE`

or

`./align/`**local_vocabularyName**`--`**remote_vocabularyName**`/LICENSE`

For TriG files, the license information should be included using the [dct:rights](http://purl.org/dc/terms/rights) property while a separate file with this information can also be uploaded.
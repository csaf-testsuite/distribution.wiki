The advisory naming convention listed here are optional, but provide a structured, simple way to test errors.

Since this is a work-in-progress (WIP), some designations are yet unused and thus, compatibility untested. Those will be marked with a ```*```. 

### Filename

Each test-case for each breach of the CSAF Standard that changes anything in one or more advisories has their own advisories, whose names are constructed as follows:

```[Source]_[Requirement][TLP][Number]``` where:
* [Source] is an unique identifier for the source of the error, currently:
  * r7: [Requirements for Distributing CSAF Documents](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html#71-requirements)
  * r6: [Tests for CSAF Advisory Conformity](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html#7111-requirement-11-one-folder-per-year)
    * Other identifiers, those possibly outside of the requirements are still a WIP, but I recommend something like ```is``` for issue when documented as a Github issue within [csaf-testsuite/distribution](https://github.com/csaf-testsuite/distribution/issues), which would allow to use the issues as a lexicon of mistakes
* [Requirement] is a unique identifier for which part of the source is addressed:
  * some sources might have nested lists of requirements, which would be concatenated with _, for example ["6.1.27.2 Document References" within the CSAF Standard](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html#61272-document-references) would lead with ```r6_1_27_2```
* [TLP] is the TLP-level of the file:
  * ```w``` for ```TLP:WHITE```
  * ```g``` for ```TLP:GREEN```
  * ```a``` for ```TLP:AMBER```
  * ```r``` for ```TLP:RED```
  * ```c```* for ```TLP:CLEAR```
  * ```u```* for advisories without TLP-level
  * ```a+```* for ```TLP:AMBER+STRICT```

* [Number] is a unique number in case ```[Source]_[Requirement][TLP]``` is identical for one or more files


As a full example: ```r6_1_27_1w0.json``` would then be able to be read as:
 * ```r6```: Tests
 * ```_1_27_1```
   * ```_1```: Mandatory Tests
   * ```_27```: Profile Tests
   * ```_1```: Document Notes
 * ```w```: TLP:WHITE
 * ```0```: First advisory

### Folder

CSAF Advisories are sorted into folders depending on their ```/document/tracking/initial_release_date```
For artificial advisories created to mock specific errors, we chose to use the following convention to choose release dates in order to simplify the structure:
* ```2025```: Requirements for Distributing CSAF Documents
* ```2024```: Mandatory Tests
* ```2023```: Optional Tests
* ```2022```: Informative Tests
* ```2021```*: Issues
# Overview
This page documents the newly created branches that derive from the correct branch `Providerstruct`. Each of these branches contains errors related to the [CSAF Version 2.0](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html) requirements. The purpose of this documentation is to provide a centralized view of what has already been changed

# Overall changes
- URLs replaced by delimiter (`$((`and `))$`)
- *.asc, *.sha256, *.sha512 files removed. These files are created automatically in the [contravider tool](https://github.com/csaf-testsuite/contravider).

# Current Issues

The Informational, Optional and Mandatory tests have not been fully checked for conformity.

Branch 2 (7.1.2_Requirement_2_Filename ) has a number of issues when tested against the used-for-testing [CSAF Checker](https://github.com/gocsaf/csaf?tab=readme-ov-file#csaf_checker). Unclear if the issue is on the checkers side or the repositories, so for now noted here.

Branch 15 (7.1.15_Requirement_15_ROLIE_Feed) has an unexplained error in Requirement 19. However, since Requirement 15 does alter the signatures (and Requirement 19 is about the signatures), the error might be intended.

Branch 7 (7.1.7_Requirement_7_provider-metadata.json) causes a number of errors in other requirements, but those are to be expected without a functional PMD.

[6.1.6_Contradicting_Product_Status](https://github.com/csaf-testsuite/distribution/tree/6.1.6_Contradicting_Product_Status) has additional errors introduced.

# Changes branch
| Branch Name                                                   | Affected Path | Description of Changes           |
|:--------------------------------------------------------------|-----|-----------------------------|
| 7.1.1_Requirement_1_Valid_CSAF_Document                       | `csaf/white/2020/white_1.json` | Change `tracking.status` to `incorrect status` in file `csaf/white/2020/white_1.json` and generate the signature and integrity files.                             |
| 7.1.2_Requirement_2_Filename                                  | `csaf/white/2018/white_3.json` | Change document.tracking.id to white_1 in <br> `csaf/white/2018/white_3.json`.  |
| 7.1.3_Requirement_3_TLS                                       | | Is a server configuration.                              |
| 7.1.4_Requirement_4_TLP_WHITE                                 | `csaf/amber/2019/amber_2.json` |  `csaf/amber/2019/amber_2.json` is now TLP:WHITE and still access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for amber and white also updated|
| 7.1.5_Requirement_5_TLP_AMBER_and_TLP_RED                     |`csaf/white/2019/white_2.json`  | `csaf/white/2019/white_2.json` is now TLP:RED and still not access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for red and white also updated                              |
| 7.1.6_Requirement_6_No_Redirects                              | |  Is a server configuration.                             |
| 7.1.7_Requirement_7_provider-metadata.json                    | `csaf/provider-metadata.json` |  Remove `csaf/provider-metadata.json`    |
| 7.1.8_Requirement_8_security.txt                              | `security.txt` |  Remove `security.txt`  |
| 7.1.9_Requirement_9_Well-known_URL_for_provider-metadata.json | `csaf/provider-metadata.json` |  Change https to http in `canonical_url` in `csaf/provider-metadata.json`  |
| 7.1.10_Requirement_10_DNS_Path                                | |  Is a server configuration.                             |
| 7.1.11_Requirement_11_One_folder_per_year                     | `csaf/green/2020` |  Rename folder `csaf/green/2020` to `csaf/green/2020_incorrect`    |
| 7.1.12_Requirement_12_index.txt                               | `csaf/amber/index.txt` |  Remove `csaf/amber/index.txt`                 |
| 7.1.13_Requirement_13_changes.csv                             | `csaf/white/changes.csv`|  Change sorting order in `csaf/white/changes.csv` |
| 7.1.14_Requirement_14_Directory_listings                      | |  Is a server configuration.                             |
| 7.1.15_Requirement_15_ROLIE_Feed                              | `csaf/red/csaf-feed-tlp-white.json`   |  Remove field `feed.entry.link.rel = signature` for white_2.json                     |
| 7.1.16_Requirement_16_ROLIE_service_document                  | `csaf/service.json`  |  Remove JSON formatting by removing the first`{` and last `}` from file `csaf/service.json`                             |
| 7.1.17_Requirement_17_ROLIE_category_document                 | `csaf/white/category-white.json` |  Remove JSON formatting from file `csaf/white/category-white.json` by removing the file content                             |
| ~~7.1.19_Requirement_19_Signatures~~                           | ~~`csaf/white/2020/white_1.json.asc`~~ | Not in scope, but a branch is available. ~~Remove `csaf/white/2020/white_1.json.asc`~~     |
|6.1.6_Contradicting_Product_Status|csaf/white/2017/white_4.json| Have p1 be both known affected and known not affected. NOTE: Currently also leads to errors like missing remiadiation. Needs fix|
|6.1.12_Language|csaf/white/2020/white_11.json|Invalid language "ez"|

# Folder structure
```
.
├── csaf
│   ├── amber
│   │   ├── 2018
│   │   │   ├── amber_3.json
│   │   ├── 2019
│   │   │   ├── amber_2.json
│   │   ├── 2020
│   │   │   ├── amber_1.json
│   │   ├── category-amber.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-amber.json
│   │   └── index.txt
│   ├── green
│   │   ├── 2018
│   │   │   ├── green_3.json
│   │   ├── 2019
│   │   │   ├── green_2.json
│   │   ├── 2020
│   │   │   ├── green_1.json
│   │   ├── category-green.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-green.json
│   │   └── index.txt
│   ├── openpgp
│   │   └── publickey.asc
│   ├── provider-metadata.json
│   ├── red
│   │   ├── 2018
│   │   │   ├── red_3.json
│   │   ├── 2019
│   │   │   ├── red_2.json
│   │   ├── 2020
│   │   │   ├── red_1.json
│   │   ├── category-red.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-red.json
│   │   └── index.txt
│   ├── service.json
│   └── white
│       ├── 2017
│       │   ├── white_4.json
│       ├── 2018
│       │   ├── white_3.json
│       ├── 2019
│       │   ├── white_2.json
│       ├── 2020
│       │   ├── white_1.json
│       │   ├── white_11.json
│       ├── category-white.json
│       ├── changes.csv
│       ├── csaf-feed-tlp-white.json
│       └── index.txt
└── security.txt
```

------------------------------

# CSAF 2.1 Branches

[2.1_main](https://github.com/csaf-testsuite/distribution/tree/2.1_main)

Derived from the main branch for the 2.0 specification by making the following changes:

All documents that were previously TLP:WHITE are now TLP:CLEAR

Quotes at the start and end of each entry within Changes.csv were removed

The other changed requirements are either Server-side or already fulfilled regardless.

2.1_7.1.1_Requirement_1_Valid_CSAF_Document:
Change `tracking.status` to `incorrect status` in file `csaf/clear/2020/white_1.json`

-------------------------------

# Other Branches

https://github.com/csaf-testsuite/contravider/issues/12 lead to branch [issue_12](https://github.com/csaf-testsuite/distribution/tree/issue_12):

data/.well-known/csaf/white/csaf-feed-tlp-white.json: Replace 
``` "updated": "2025-05-02T06:30:34Z",``` with ```"updated": "",``` for feed.updated
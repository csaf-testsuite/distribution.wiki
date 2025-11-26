# Overview
This page documents the newly created branches that derive from the correct branch `Providerstruct`. Each of these branches contains errors related to the [CSAF Version 2.0](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html) requirements. The purpose of this documentation is to provide a centralized view of what has already been changed

# Overall changes
- URLs replaced by delimiter (`$((`and `))$`)
- *.asc, *.sha256, *.sha512 files removed. These files are created automatically in the [contravider tool](https://github.com/csaf-testsuite/contravider).

# Current Issues

The Informational, Optional and Mandatory tests have not been fully checked for conformity.

Branch 7 (7.1.7_Requirement_7_provider-metadata.json) causes a number of errors in other requirements when using the csaf_checker tool, but those are to be expected without a functional PMD.

# Changes branch
| Branch Name                                                   | Affected Path | Description of Changes           |
|:--------------------------------------------------------------|-----|-----------------------------|
| 7.1.1_Requirement_1_Valid_CSAF_Document                       | `csaf/white/2025/r7_1w0.json` | Change `tracking.status` to `incorrect status` in file `csaf/white/2025/r7_1w0.json`.                             |
| 7.1.2_Requirement_2_Filename                                  | `csaf/white/2025/r7_3w0.json` | Change document.tracking.id to incorrect in <br> `csaf/white/2025/r7_3w0.json`.  |
| 7.1.3_Requirement_3_TLS                                       | | Is a server configuration.                              |
| 7.1.4_Requirement_4_TLP_WHITE                                 | `csaf/amber/2025/r7_4a0.json` |  `csaf/amber/2025/r7_4a0.json` is now TLP:WHITE and still access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for amber and white also updated|
| 7.1.5_Requirement_5_TLP_AMBER_and_TLP_RED                     |`csaf/white/2025/r7_5w0.json`  | `csaf/white/2025/r7_5w0.json` is now TLP:RED and still not access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for red and white also updated                              |
| 7.1.6_Requirement_6_No_Redirects                              | |  Is a server configuration.                             |
| 7.1.7_Requirement_7_provider-metadata.json                    | `csaf/provider-metadata.json` |  Remove file content except for the beginning {.   |
| 7.1.8_Requirement_8_security.txt                              | `security.txt` |  Remove `security.txt`  |
| 7.1.9_Requirement_9_Well-known_URL_for_provider-metadata.json | `csaf/provider-metadata.json` |  Change https to http in `canonical_url` in `csaf/provider-metadata.json`  |
| 7.1.10_Requirement_10_DNS_Path                                | |  Is a server configuration.                             |
| 7.1.11_Requirement_11_One_folder_per_year                     | `csaf/white/2025/r7_11w0.json` |  Change document.tracking.release date to be within 2024, making this advisory misplaced    |
| 7.1.12_Requirement_12_index.txt                               | `csaf/white/index.txt` |  Remove entry for `csaf/white/2025/r7_12w0.json`                 |
| 7.1.13_Requirement_13_changes.csv                             | `csaf/white/changes.csv`|  Change timestamp for r7_13w0.json in `csaf/white/changes.csv` |
| 7.1.14_Requirement_14_Directory_listings                      | |  Is a server configuration.                             |
| 7.1.15_Requirement_15_ROLIE_Feed                              | `csaf/white/csaf-feed-tlp-white.json`   |  Invalidate timestamp for update in csaf-feed-tlp-white.json                     |
| 7.1.16_Requirement_16_ROLIE_service_document                  | `csaf/service.json`  |  Remove JSON formatting by removing the first`{` and last `}` from file `csaf/service.json`                             |
| 7.1.17_Requirement_17_ROLIE_category_document                 | `csaf/white/category-white.json` |  Remove JSON formatting from file `csaf/white/category-white.json` by removing the file content                             |
| ~~7.1.19_Requirement_19_Signatures~~                           | ~~`csaf/white/2020/white_1.json.asc`~~ | Not in scope, but a branch is available. ~~Remove `csaf/white/2020/white_1.json.asc`~~     |
|6.1.6_Contradicting_Product_Status|csaf/white/2024/r6_1_6w0.json| Have p1 be both known affected and known not affected.|
|6.1.12_Language|csaf/white/2024/r6_1_12w0.json|Invalid language "ez"|

# Folder structure
```
`-- .well-known
    |-- csaf
    |   |-- amber
    |   |   |-- 2025
    |   |   |   |-- amber_1.json
    |   |   |   `-- r7_4a0.json
    |   |   |-- category-amber.json
    |   |   |-- changes.csv
    |   |   |-- csaf-feed-tlp-amber.json
    |   |   |-- .directives.toml
    |   |   |-- index.txt
    |   |-- green
    |   |   |-- 2025
    |   |   |   `-- green_1.json
    |   |   |-- category-green.json
    |   |   |-- changes.csv
    |   |   |-- csaf-feed-tlp-green.json
    |   |   `-- index.txt
    |   |-- provider-metadata.json
    |   |-- red
    |   |   |-- 2025
    |   |   |   `-- red_1.json
    |   |   |-- category-red.json
    |   |   |-- changes.csv
    |   |   |-- csaf-feed-tlp-red.json
    |   |   |-- .directives.toml
    |   |   `-- index.txt
    |   |-- service.json
    |   `-- white
    |       |-- 2022
    |       |   |-- r6_3_10w0.json
    |       |   |-- r6_3_11w0.json
    |       |   |-- r6_3_1w0.json
    |       |   |-- r6_3_2w0.json
    |       |   |-- r6_3_3w0.json
    |       |   |-- r6_3_4w0.json
    |       |   |-- r6_3_5w0.json
    |       |   |-- r6_3_6w0.json
    |       |   |-- r6_3_7w0.json
    |       |   |-- r6_3_8w0.json
    |       |   `-- r6_3_9w0.json
    |       |-- 2023
    |       |   |-- r6_2_10w0.json
    |       |   |-- r6_2_11w0.json
    |       |   |-- r6_2_12w0.json
    |       |   |-- r6_2_13w0.json
    |       |   |-- r6_2_14w0.json
    |       |   |-- r6_2_15w0.json
    |       |   |-- r6_2_16w0.json
    |       |   |-- r6_2_17w0.json
    |       |   |-- r6_2_18w0.json
    |       |   |-- r6_2_19w0.json
    |       |   |-- r6_2_1w0.json
    |       |   |-- r6_2_20w0.json
    |       |   |-- r6_2_2w0.json
    |       |   |-- r6_2_3w0.json
    |       |   |-- r6_2_4w0.json
    |       |   |-- r6_2_5w0.json
    |       |   |-- r6_2_6w0.json
    |       |   |-- r6_2_7w0.json
    |       |   |-- r6_2_8w0.json
    |       |   `-- r6_2_9w0.json
    |       |-- 2024
    |       |   |-- r6_1_10w0.json
    |       |   |-- r6_1_11w0.json
    |       |   |-- r6_1_12w0.json
    |       |   |-- r6_1_13w0.json
    |       |   |-- r6_1_14w0.json
    |       |   |-- r6_1_15w0.json
    |       |   |-- r6_1_18w0.json
    |       |   |-- r6_1_19w0.json
    |       |   |-- r6_1_1w0.json
    |       |   |-- r6_1_20w0.json
    |       |   |-- r6_1_21w0.json
    |       |   |-- r6_1_22w0.json
    |       |   |-- r6_1_23w0.json
    |       |   |-- r6_1_24w0.json
    |       |   |-- r6_1_25w0.json
    |       |   |-- r6_1_26w0.json
    |       |   |-- r6_1_27_10w0.json
    |       |   |-- r6_1_27_11w0.json
    |       |   |-- r6_1_27_1w0.json
    |       |   |-- r6_1_27_2w0.json
    |       |   |-- r6_1_27_3w0.json
    |       |   |-- r6_1_27_4w0.json
    |       |   |-- r6_1_27_5w0.json
    |       |   |-- r6_1_27_6w0.json
    |       |   |-- r6_1_27_7w0.json
    |       |   |-- r6_1_27_8w0.json
    |       |   |-- r6_1_27_9w0.json
    |       |   |-- r6_1_28w0.json
    |       |   |-- r6_1_29w0.json
    |       |   |-- r6_1_2w0.json
    |       |   |-- r6_1_30w0.json
    |       |   |-- r6_1_31w0.json
    |       |   |-- r6_1_32w0.json
    |       |   |-- r6_1_33w0.json
    |       |   |-- r6_1_3w0.json
    |       |   |-- r6_1_4w0.json
    |       |   |-- r6_1_5w0.json
    |       |   |-- r6_1_6w0.json
    |       |   |-- r6_1_7w0.json
    |       |   |-- r6_1_8w0.json
    |       |   `-- r6_1_9w0.json
    |       |-- 2025
    |       |   |-- r7_11w0.json
    |       |   |-- r7_12w0.json
    |       |   |-- r7_13w0.json
    |       |   |-- r7_1w0.json
    |       |   |-- r7_2w0.json
    |       |   |-- r7_5w0.json
    |       |   `-- white_1.json
    |       |-- category-white.json
    |       |-- changes.csv
    |       |-- csaf-feed-tlp-white.json
    |       |-- index.txt
    `-- security.txt
```

------------------------------

# CSAF 2.1 Branches

[2.1_main](https://github.com/csaf-testsuite/distribution/tree/2.1_main)

Derived from an older version of the main branch for the 2.0 specification by making the following changes:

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
# Overview
This page documents the newly created branches that derive from the correct branch `Providerstruct`. Each of these branches contains errors related to the [CSAF Version 2.0](https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html) requirements. The purpose of this documentation is to provide a centralized view of what has already been changed

# Overall changes
- URLs replaced by delimiter (`$((`and `))$`)
- TODO: *.asc, *.sha256, *.sha512 files removed. These files are created automatically in the [contravider tool](https://github.com/csaf-testsuite/contravider).

# Changes branch
| Branch Name                                                   | Affected Path | Description of Changes           |
|:--------------------------------------------------------------|-----|-----------------------------|
| 7.1.1_Requirement_1_Valid_CSAF_Document                       | `csaf/red/2018/red_3.json` | Change `tracking.status` to `incorrect status` in file `csaf/red/2018/red_3.json` and generate the signature and integrity files.                             |
| 7.1.2_Requirement_2_Filename                                  | `csaf/amber/2020/amber_1.json` <br> `csaf/amber/2020/amber_1.json.asc`<br> `csaf/amber/2020/amber_1.json.sha256` <br> `csaf/amber/2020/amber_1.json.sha512`| Rename `csaf/amber/2020/amber_1.[json, json.asc, json.sha256, json.sha512]` to <br> `amber#1.*` and update the signature and hash files  |
| 7.1.3_Requirement_3_TLS                                       | | Is a server configuration.                              |
| 7.1.4_Requirement_4_TLP:WHITE                                 | `csaf/amber/2019/amber_2.json` |  `csaf/amber/2019/amber_2.json` is now TLP:WHITE and still access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for amber and white also updated|
| 7.1.5_Requirement_5_TLP:AMBER_and_TLP:RED                     |`csaf/white/2019/white_2.json`  | `csaf/white/2019/white_2.json` is now TLP:RED and still not access-protected. All signatures and hashes for this file updated as well. Csaf-feeds for red and white also updated                              |
| 7.1.6_Requirement_6_No_Redirects                              | |  Is a server configuration.                             |
| 7.1.7_Requirement_7_Provider-metadata.json                    | `csaf/provider-metadata.json` |  Remove `csaf/provider-metadata.json`    |
| 7.1.8_Requirement_8_security.txt                              | `security.txt` |  Remove `security.txt`  |
| 7.1.9_Requirement_9_Well-known_URL_for_provider-metadata.json | `csaf/provider-metadata.json` |  Change https to http in `canonical_url` in `csaf/provider-metadata.json`  |
| 7.1.10_Requirement_10_DNS_Path                                | |  Is a server configuration.                             |
| 7.1.11_Requirement_11_One_Folder_per_Year                     | `csaf/green/2020` |  Rename folder `csaf/green/2020` to `csaf/green/2020_incorrect`    |
| 7.1.12_Requirement_12_index.txt                               | `csaf/amber/index.txt` |  Remove `csaf/amber/index.txt`                 |
| 7.1.13_Requirement_13_changes.csv                             | `csaf/white/changes.csv`|  Change sorting order in `csaf/white/changes.csv` |
| 7.1.14_Requirement_14_Directory_listings                      | |  Is a server configuration.                             |
| 7.1.15_Requirement_15_ROLIE_Feed                              | `csaf/red/csaf-feed-tlp-red.json`   |  Remove field `feed.entry.link.rel = signature`                             |
| 7.1.16_Requirement_16_ROLIE_service_document                  | `csaf/service.json`  |  Remove JSON formatting by removing the `{` and `}` from file `csaf/service.json`                             |
| 7.1.17_Requirement_17_ROLIE_category_document                 | `csaf/red/category-red.json` |  Remove JSON formatting from file `csaf/red/category-red.json` by removing the file content                             |
| ~~7.1.19_Requirement_19_Signatures~~                           | ~~`csaf/white/2020/white_1.json.asc`~~ | Not in scope, but a branch is available. ~~Remove `csaf/white/2020/white_1.json.asc`~~     |


# Folder structure
```
.
├── csaf
│   ├── amber
│   │   ├── 2018
│   │   │   ├── amber_3.json
│   │   │   ├── amber_3.json.asc
│   │   │   ├── amber_3.json.sha256
│   │   │   └── amber_3.json.sha512
│   │   ├── 2019
│   │   │   ├── amber_2.json
│   │   │   ├── amber_2.json.asc
│   │   │   ├── amber_2.json.sha256
│   │   │   └── amber_2.json.sha512
│   │   ├── 2020
│   │   │   ├── amber_1.json
│   │   │   ├── amber_1.json.asc
│   │   │   ├── amber_1.json.sha256
│   │   │   └── amber_1.json.sha512
│   │   ├── category-amber.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-amber.json
│   │   └── index.txt
│   ├── green
│   │   ├── 2018
│   │   │   ├── green_3.json
│   │   │   ├── green_3.json.asc
│   │   │   ├── green_3.json.sha256
│   │   │   └── green_3.json.sha512
│   │   ├── 2019
│   │   │   ├── green_2.json
│   │   │   ├── green_2.json.asc
│   │   │   ├── green_2.json.sha256
│   │   │   └── green_2.json.sha512
│   │   ├── 2020
│   │   │   ├── green_1.json
│   │   │   ├── green_1.json.asc
│   │   │   ├── green_1.json.sha256
│   │   │   └── green_1.json.sha512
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
│   │   │   ├── red_3.json.asc
│   │   │   ├── red_3.json.sha256
│   │   │   └── red_3.json.sha512
│   │   ├── 2019
│   │   │   ├── red_2.json
│   │   │   ├── red_2.json.asc
│   │   │   ├── red_2.json.sha256
│   │   │   └── red_2.json.sha512
│   │   ├── 2020
│   │   │   ├── red_1.json
│   │   │   ├── red_1.json.asc
│   │   │   ├── red_1.json.sha256
│   │   │   └── red_1.json.sha512
│   │   ├── category-red.json
│   │   ├── changes.csv
│   │   ├── csaf-feed-tlp-red.json
│   │   └── index.txt
│   ├── service.json
│   └── white
│       ├── 2018
│       │   ├── white_3.json
│       │   ├── white_3.json.asc
│       │   ├── white_3.json.sha256
│       │   └── white_3.json.sha512
│       ├── 2019
│       │   ├── white_2.json
│       │   ├── white_2.json.asc
│       │   ├── white_2.json.sha256
│       │   └── white_2.json.sha512
│       ├── 2020
│       │   ├── white_1.json
│       │   ├── white_1.json.asc
│       │   ├── white_1.json.sha256
│       │   └── white_1.json.sha512
│       ├── category-white.json
│       ├── changes.csv
│       ├── csaf-feed-tlp-white.json
│       └── index.txt
└── security.txt
```
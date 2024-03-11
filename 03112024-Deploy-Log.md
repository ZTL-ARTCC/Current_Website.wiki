# 03/11/2024 Deploy Log
_Deploy Tag:_ `v2024.03.11`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#488](https://github.com/ZTL-ARTCC/Current_Website/pull/488) | |
| [#371](https://github.com/ZTL-ARTCC/Current_Website/issues/371) | [#491](https://github.com/ZTL-ARTCC/Current_Website/pull/491) | |
| NOISS | [#489](https://github.com/ZTL-ARTCC/Current_Website/pull/489) | |
| NOISS | [#490](https://github.com/ZTL-ARTCC/Current_Website/pull/490) | |
| NOISS | [#493](https://github.com/ZTL-ARTCC/Current_Website/pull/493) | |
| [#463](https://github.com/ZTL-ARTCC/Current_Website/issues/463) | [#492](https://github.com/ZTL-ARTCC/Current_Website/pull/492) | |
| [#443](https://github.com/ZTL-ARTCC/Current_Website/issues/443) | [#494](https://github.com/ZTL-ARTCC/Current_Website/pull/494) | |

**Deploy Notes**
* Upgrade to 8.3 prior to deploying
* Verify that no duplicate IDs exist in the `roster` database before deploying

**New Features in Deploy**
* Moves PHP version to 8.3
* Automatically update support events that have not been verified
* Allow defining an email to use when loading the roster locally
* Move VATUSA training ticket sync logic to an hourly command

**Bug Fixes in Deploy**
* Corrects download attribute in internal file browser
* Updates link to EA backend for training staff
* Add primary key (id) to roster
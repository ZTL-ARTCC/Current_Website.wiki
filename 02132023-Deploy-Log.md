# 02/13/2023 Deploy Log
_Deploy Tag:_ `v2023.02.13`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#253](https://github.com/ZTL-ARTCC/Current_Website/pull/253) | |
| NOISS | [#249](https://github.com/ZTL-ARTCC/Current_Website/pull/249) | |
| [#230](https://github.com/ZTL-ARTCC/Current_Website/issues/230) | [#254](https://github.com/ZTL-ARTCC/Current_Website/pull/254) | |
| [#245](https://github.com/ZTL-ARTCC/Current_Website/issues/245) | [#256](https://github.com/ZTL-ARTCC/Current_Website/pull/256) | |
| [#191](https://github.com/ZTL-ARTCC/Current_Website/issues/191) | [#258](https://github.com/ZTL-ARTCC/Current_Website/pull/258) | |
| NOISS | [#260](https://github.com/ZTL-ARTCC/Current_Website/pull/260) | |
| [#202](https://github.com/ZTL-ARTCC/Current_Website/issues/202) | [#259](https://github.com/ZTL-ARTCC/Current_Website/pull/259) | |
| NOISS | [#261](https://github.com/ZTL-ARTCC/Current_Website/pull/261) | |
| [#235](https://github.com/ZTL-ARTCC/Current_Website/issues/235) | [#257](https://github.com/ZTL-ARTCC/Current_Website/pull/257) | |

**Deploy Notes**
* Verify that cloudflare asset cache has been dumped

**New Features in Deploy**
* Adds datepicker logic to realops flight add/edit
* Adds pilot email in realops admin view
* Upgrade ckeditor and move to npm management

**Bug Fixes in Deploy**
* Bump symfony/http-kernel from 6.0.16 to 6.0.20
* Realops pilot booking issues fixed - ID is now being assigned properly on login
* Removes extra column from admin new feedback view

**Tech Debt**
* Removes old sidebar chat and associated db table
* Removes old TrainingController and associated methods
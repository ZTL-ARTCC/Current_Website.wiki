# 05/13/2024 Deploy Log
_Deploy Tag:_ `v2024.05.13`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#574](https://github.com/ZTL-ARTCC/Current_Website/pull/574) | |
| NOISS | [#578](https://github.com/ZTL-ARTCC/Current_Website/pull/578) | |
| [#544](https://github.com/ZTL-ARTCC/Current_Website/issues/544) | [#579](https://github.com/ZTL-ARTCC/Current_Website/pull/579) | |
| [#576](https://github.com/ZTL-ARTCC/Current_Website/issues/576) | [#577](https://github.com/ZTL-ARTCC/Current_Website/pull/577) | |
| [#538](https://github.com/ZTL-ARTCC/Current_Website/issues/538) | [#569](https://github.com/ZTL-ARTCC/Current_Website/pull/569) | `realops` |
| [#464](https://github.com/ZTL-ARTCC/Current_Website/issues/464) | [#575](https://github.com/ZTL-ARTCC/Current_Website/pull/575) | |
| NOISS | [#573](https://github.com/ZTL-ARTCC/Current_Website/pull/573) | |

**Deploy Notes**
* While deploying to staging, #579 caused some migration issues
  * This was resolved by manually running `php artisan migrate` on the machine (where the original deploy failed) and then rerunning the deploy

**New Features in Deploy**
* Implement queuing
* Create a UI to monitor background tasks
* Add a command to reset the database
* Added TZ indicator to ATC booking page
* Realops pilots can now book more than 1 flight

**Bug Fixes in Deploy**
* Fixes bugs in controller edit (saving certification changes and solo cert push)
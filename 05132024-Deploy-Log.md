# 05/13/2024 Deploy Log
_Deploy Tag:_ `vX.X.X`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#574](https://github.com/ZTL-ARTCC/Current_Website/pull/574) | |
| NOISS | [#578](https://github.com/ZTL-ARTCC/Current_Website/pull/578) | |
| [#544](https://github.com/ZTL-ARTCC/Current_Website/issues/544) | [#579](https://github.com/ZTL-ARTCC/Current_Website/pull/579) | |
| [#576](https://github.com/ZTL-ARTCC/Current_Website/issues/576) | [#577](https://github.com/ZTL-ARTCC/Current_Website/pull/577) | |

**Deploy Notes**
* While deploying to staging, #579 caused some migration issues
  * This was resolved by manually running `php artisan migrate` on the machine (where the original deploy failed) and then rerunning the deploy

**New Features in Deploy**
* Implement queuing
* Create a UI to monitor background tasks
* Add a command to reset the database
* Added TZ indicator to ATC booking page

**Bug Fixes in Deploy**
# 04/10/2023 Deploy Log
_Deploy Tag:_ `v2023.04.10`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#241](https://github.com/ZTL-ARTCC/Current_Website/issues/241) | [#280](https://github.com/ZTL-ARTCC/Current_Website/pull/280) | NA |
| [#243](https://github.com/ZTL-ARTCC/Current_Website/issues/243) | [#282](https://github.com/ZTL-ARTCC/Current_Website/pull/282) | NA |
| [#263](https://github.com/ZTL-ARTCC/Current_Website/issues/263) | [#270](https://github.com/ZTL-ARTCC/Current_Website/pull/270) | NA |
| NOISS | [#269](https://github.com/ZTL-ARTCC/Current_Website/pull/269) | NA |
| [#283](https://github.com/ZTL-ARTCC/Current_Website/issues/283) | [#284](https://github.com/ZTL-ARTCC/Current_Website/pull/284) | `event_assignment_toggle` |

**Deploy Notes**
* Verified on 4/9 that PROD and all support environments are running PHP 8.1

**New Features in Deploy**
* Upgrades Laravel to 10.x baseline
* Upgrades PHP version to 8.1
* Add cloudflare cache clearing step to deploy workflow
* Allow toggling of displaying event assignments

**Bug Fixes in Deploy**
* Fixes 'Controller Online' logic by validating time before Carbon init
* Prevents API key leakage by removing URLs from error messages
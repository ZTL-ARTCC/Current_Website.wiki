# 11/17/2025 Deploy Log
_Deploy Tag:_ `v2025.11.18-1`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#444](https://github.com/ZTL-ARTCC/Current_Website/issues/444) | [#810](https://github.com/ZTL-ARTCC/Current_Website/pull/810) | |
| [#806](https://github.com/ZTL-ARTCC/Current_Website/issues/806) | [#814](https://github.com/ZTL-ARTCC/Current_Website/pull/814) | |
| NOISS | [#816](https://github.com/ZTL-ARTCC/Current_Website/pull/816) | |
| NOISS | [#817](https://github.com/ZTL-ARTCC/Current_Website/pull/817) | |
| NOISS | [#818](https://github.com/ZTL-ARTCC/Current_Website/pull/818) | |
| NOISS | [#819](https://github.com/ZTL-ARTCC/Current_Website/pull/819) | |
| NOISS | [#820](https://github.com/ZTL-ARTCC/Current_Website/pull/820) | |
| NOISS | [#821](https://github.com/ZTL-ARTCC/Current_Website/pull/821) | |
| NOISS | [#822](https://github.com/ZTL-ARTCC/Current_Website/pull/822) | |
| NOISS | [#823](https://github.com/ZTL-ARTCC/Current_Website/pull/823) | |
| NOISS | [#824](https://github.com/ZTL-ARTCC/Current_Website/pull/824) | |

**Deploy Notes**

**New Features in Deploy**
* JS helper that ensures proper formatting of times entered into training tickets
* Have button allowing trainers to search by trainers created by them

**Bug Fixes in Deploy**
* Fix ATC bookings
* Add error protection to Scheddy calls to prevent API-related failures
* Fix airport search
* Fix training staff roster update bug
* Fixes JS issues associated with ramp maps

**Dependencies Updated**
* Migrate from Laravel Mix to Vite
* Bump symfony/http-foundation from 7.3.4 to 7.3.7
* Bump vite from 3.2.11 to 5.4.21
* Bump axios to resolve vulnerability
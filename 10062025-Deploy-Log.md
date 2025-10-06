# 10/06/2025 Deploy Log
_Deploy Tag:_ `v2025.10.06-1`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#788](https://github.com/ZTL-ARTCC/Current_Website/pull/788) | |
| NOISS | [#789](https://github.com/ZTL-ARTCC/Current_Website/pull/789) | |
| NOISS | [#790](https://github.com/ZTL-ARTCC/Current_Website/pull/790) | |
| NOISS | [#792](https://github.com/ZTL-ARTCC/Current_Website/pull/792) | |
| NOISS | [#793](https://github.com/ZTL-ARTCC/Current_Website/pull/793) | |
| NOISS | [#794](https://github.com/ZTL-ARTCC/Current_Website/pull/794) | |
| [#795](https://github.com/ZTL-ARTCC/Current_Website/issues/795) | [#799](https://github.com/ZTL-ARTCC/Current_Website/pull/799) | |
| [#796](https://github.com/ZTL-ARTCC/Current_Website/issues/796) | [#798](https://github.com/ZTL-ARTCC/Current_Website/pull/798) | |
| NOISS | [#800](https://github.com/ZTL-ARTCC/Current_Website/pull/800) | |
| NOISS | [#803](https://github.com/ZTL-ARTCC/Current_Website/pull/803) | |
| NOISS | [#802](https://github.com/ZTL-ARTCC/Current_Website/pull/802) | |
| [#748](https://github.com/ZTL-ARTCC/Current_Website/issues/748) | [#801](https://github.com/ZTL-ARTCC/Current_Website/pull/801) | |
| NOISS | [#804](https://github.com/ZTL-ARTCC/Current_Website/pull/804) | |

**Deploy Notes**
* Update cron php path to 8.4
* Ensure prod is running php 8.4

**New Features in Deploy**
* PHP 8.4

**Bug Fixes in Deploy**
* Fixes "airport airport" bug in airfield view
* Fixes an errant text bug near the Discord role sync button on the profile view
* Updates the API link for pulling METAR/TAF data
* Allow training staff to remove controller certifications on the roster
* Prevents UpdateWeather from failing when no airfields are configured

**Dependencies Updated**
* Bump livewire/livewire from 3.6.2 to 3.6.4
* Bump on-headers and compression
* Bump form-data from 4.0.0 to 4.0.4
* Bump sha.js from 2.4.11 to 2.4.12
* Bump cipher-base from 1.0.4 to 1.0.6
* Bump phpoffice/phpspreadsheet from 1.29.10 to 1.30.0
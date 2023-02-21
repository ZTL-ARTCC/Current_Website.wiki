# 02/21/2023 Deploy Log
_Deploy Tag:_ `v2023.02.21`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#232](https://github.com/ZTL-ARTCC/Current_Website/issues/232) | [#267](https://github.com/ZTL-ARTCC/Current_Website/pull/267) | |
| [#200](https://github.com/ZTL-ARTCC/Current_Website/issues/200) | [#262](https://github.com/ZTL-ARTCC/Current_Website/pull/262) | |
| NOISS | [#268](https://github.com/ZTL-ARTCC/Current_Website/pull/268) | |

**Deploy Notes**
* This update changes styles... need to dump cache

**New Features in Deploy**
* Ability to dump realops data
* Update home page styles
* Reduces event banner size for faster loading on home page and events list
* Adds hover background effects for Weather and News/Calendar tiles
* Adds modal pop-up that displays body text of news and calendar items
* Finds the VATUSA forums ID for events and creates a link on the banner for users that are not signed-in (ZTL members that are signed in get a link to the internal page for that specific event)
* Adds a console command and cron event to facilitate VATUSA API calls to lookup event data
* Updates the footer text
* Restyles the info/warning banner so the background matches the dark theme

**Bug Fixes in Deploy**
* Fixes close script tag for app.js imports
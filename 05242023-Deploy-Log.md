# 05/24/2023 Deploy Log
_Deploy Tag:_ `v2023.05.24`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#288](https://github.com/ZTL-ARTCC/Current_Website/pull/288) | |
| [#294](https://github.com/ZTL-ARTCC/Current_Website/issues/294) | [#295](https://github.com/ZTL-ARTCC/Current_Website/pull/295) | |
| NOISS | [#299](https://github.com/ZTL-ARTCC/Current_Website/pull/299) | `online_controller_debug` |
| [#289](https://github.com/ZTL-ARTCC/Current_Website/issues/289) | [#298](https://github.com/ZTL-ARTCC/Current_Website/pull/298) | |
| [#275](https://github.com/ZTL-ARTCC/Current_Website/issues/275) [#286](https://github.com/ZTL-ARTCC/Current_Website/issues/286) [#287](https://github.com/ZTL-ARTCC/Current_Website/issues/287) [#297](https://github.com/ZTL-ARTCC/Current_Website/issues/297) | [#296](https://github.com/ZTL-ARTCC/Current_Website/pull/296) | |

**Deploy Notes**
* Add toggle `online_controller_debug`

**New Features in Deploy**
* Adds TS3 integration on controller profile page
* Adds debugging toggle to alert WM of failed online controller updates
* Adds row separators in the file browser to create sections within a tab (FE-requested)
* Modifies event reminder emails to send generic info to controllers with no position assigned
* Adds ability for staff to delete event sign-ups
* Adds position ID detail field for event position assignments

**Bug Fixes in Deploy**
* Adds null API reply protection to online controller method
* Prevents position assignments from leaking through the event sign-up form before they are made visible
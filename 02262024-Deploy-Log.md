# 02/26/2024 Deploy Log
_Deploy Tag:_ `v2024.02.27`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#460](https://github.com/ZTL-ARTCC/Current_Website/issues/460) | [#465](https://github.com/ZTL-ARTCC/Current_Website/pull/465) ||
| NOISS | [#473](https://github.com/ZTL-ARTCC/Current_Website/pull/473) |  |
| [#482](https://github.com/ZTL-ARTCC/Current_Website/issues/482) | [#484](https://github.com/ZTL-ARTCC/Current_Website/pull/484) ||
| [#472](https://github.com/ZTL-ARTCC/Current_Website/issues/472) | [#475](https://github.com/ZTL-ARTCC/Current_Website/pull/475) ||
| [#469](https://github.com/ZTL-ARTCC/Current_Website/issues/469) | [#478](https://github.com/ZTL-ARTCC/Current_Website/pull/478) ||
| [#476](https://github.com/ZTL-ARTCC/Current_Website/issues/476) | [#479](https://github.com/ZTL-ARTCC/Current_Website/pull/479) ||
| [#234](https://github.com/ZTL-ARTCC/Current_Website/issues/234) | [#480](https://github.com/ZTL-ARTCC/Current_Website/pull/480) | `realops` |
| [#471](https://github.com/ZTL-ARTCC/Current_Website/issues/471) | [#481](https://github.com/ZTL-ARTCC/Current_Website/pull/481) ||
| [#228](https://github.com/ZTL-ARTCC/Current_Website/issues/228) | [#474](https://github.com/ZTL-ARTCC/Current_Website/pull/474) ||
| NOISS | [#485](https://github.com/ZTL-ARTCC/Current_Website/pull/485) ||
| NOISS | [#477](https://github.com/ZTL-ARTCC/Current_Website/pull/477) ||

**Deploy Notes**
- Removes two unused/orphaned blades

**New Features in Deploy**
- Bump ckeditor/ckeditor from 4.20.1 to 4.24.0
- Implements realops flight exports to CSV

**Bug Fixes in Deploy**
- Fixed capitalization for "TeamSpeak" across the website.
- Fixed typo in pilot guide under clearance delivery
- Fixed bug that is preventing mixed JS from executing properly
- Corrects airport search public routine, fixes weather API endpoint
- Restores dashboard and stats page green/red color styles
- Fixes bug that prevented staff role un-assignment
- Removes buggy datetimepickers from event admin views
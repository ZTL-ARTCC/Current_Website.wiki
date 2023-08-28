# 08/28/2023 Deploy Log
_Deploy Tag:_ `v2023.08.28`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#344](https://github.com/ZTL-ARTCC/Current_Website/pull/344) | N/A |
| [#312](https://github.com/ZTL-ARTCC/https://github.com/ZTL-ARTCC/Current_Website/issues/312), [#323](https://github.com/ZTL-ARTCC/Current_Website/issues/323) | [#335](https://github.com/ZTL-ARTCC/Current_Website/pull/335) | N/A |
| [#345](https://github.com/ZTL-ARTCC/Current_Website/issues/345) | [#346](https://github.com/ZTL-ARTCC/Current_Website/pull/346) | N/A |
| NOISS | [#347](https://github.com/ZTL-ARTCC/Current_Website/pull/347) | N/A |

**Deploy Notes**
- The VATUSA API base URL is now configurable with the environment variable `VATUSA_BASE_URL` - it defaults to `https://api.vatusa.net` so no changes are needed on production instances, but you can add `VATUSA_BASE_URL=https://api.vatusa.net` if needed
- **Major Change** - New dependencies added due to merge of #335. Take care with deployment to ensure it is successful to avoid downtime - ensure the site starts and is accessible - errors will show themselves when you attempt to migrate

**New Features in Deploy**
- Upon logging in for the first time after this deployment the user's timezone will be automatically detected and saved to their profile
- Adds a dropdown to the profile change to allow the user to configure their timezone
- Rework the profile TS3 UI to be a more general profile options menu
- All event times can now be viewed or submitted in the user's local timezone
- The broadcast email toggle has been moved from the top bar to the profile page to make room for dark mode selector coming with dark mode

**Bug Fixes in Deploy**
- Remove old unused multi-registration system
- Updates Denver overflight API URL
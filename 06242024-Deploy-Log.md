# 06/24/2024 Deploy Log
_Deploy Tag:_ `v2024.06.24`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#414](https://github.com/ZTL-ARTCC/Current_Website/issues/414) | [#566](https://github.com/ZTL-ARTCC/Current_Website/pull/566) | |
| [#583](https://github.com/ZTL-ARTCC/Current_Website/issues/583) | [#587](https://github.com/ZTL-ARTCC/Current_Website/pull/587) | |
| NOISS | [#589](https://github.com/ZTL-ARTCC/Current_Website/pull/589) | |
| NOISS | [#590](https://github.com/ZTL-ARTCC/Current_Website/pull/590) | |
| NOISS | [#591](https://github.com/ZTL-ARTCC/Current_Website/pull/591) | |
| NOISS | [#592](https://github.com/ZTL-ARTCC/Current_Website/pull/592) | |

**Deploy Notes**
- Check server PHP version 8.3 or higher
- Updates Laravel framework baseline to 11x
- Bump ws from 8.16.0 to 8.17.1 (dependabot)

**New Features in Deploy**

**Bug Fixes in Deploy**
- Removes roles from staff that are no longer on the roster and prevents them from showing up on the staff view
- Corrects several typos in the realops blade (Spatie update)
- Updates local dev environment role assignment to Laratrust 8x standard
- Updates middleware to comply with Laratrust 8.x formatting
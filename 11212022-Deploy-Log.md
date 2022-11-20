# 11/21/2022 Deploy Log - BLOCKED
_Deploy Tag:_ 

**Block Reason**  
Remove this once a deploy is unblocked.

**Stories Deployed**
| Story        | PR        |
| ------------ | --------- |
| [#205](https://github.com/ZTL-ARTCC/Current_Website/issues/205) | [#207](https://github.com/ZTL-ARTCC/Current_Website/pull/207) |
| NOISS | [#208](https://github.com/ZTL-ARTCC/Current_Website/pull/208) |
| NA | [#209](https://github.com/ZTL-ARTCC/Current_Website/pull/209) |
| [#173](https://github.com/ZTL-ARTCC/Current_Website/issues/173) | [#206](https://github.com/ZTL-ARTCC/Current_Website/pull/206) |
| NA | [#210](https://github.com/ZTL-ARTCC/Current_Website/pull/210) |

**Deploy Notes**
* VATSIM Connect client & secrets configured and added to .env for prod site

**New Features in Deploy**
* Added functionality for INS/MTR to revoke a tower solo cert
* Changes SSO from VATUSA ULS pass-thru to authentication directly with VATSIM Connect
* Adds Thanksgiving-themed logo to home page and controller dashboard

**Bug Fixes in Deploy**
* Upgrades `node-setup` from `v1` to `v3` in `build/validate` workflow
* Bump `loader-utils` from `1.4.1` to `1.4.2`
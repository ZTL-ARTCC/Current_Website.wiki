# 10/16/2023 Deploy Log
_Deploy Tag:_ `v2023.10.16`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| NOISS | [#383](https://github.com/ZTL-ARTCC/Current_Website/pull/383) | N/A |
| [#367](https://github.com/ZTL-ARTCC/Current_Website/issues/376) | [#393](https://github.com/ZTL-ARTCC/Current_Website/pull/393) | N/A

**Deploy Notes**
- New env var `VATUSA_API_BASE`. Defaults to `https://api.vatusa.net`. No changes needed.
-  ATC Badge order can sometimes appear out of order. Monitor and report if instance of incorrect badges occur.  

**New Features in Deploy**
- VATUSA API base is now configurable

**Bug Fixes in Deploy**
- Fixed error in ATC badges which would crash homepage without an ATC station online
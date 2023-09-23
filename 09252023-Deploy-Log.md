# 09/25/2023 Deploy Log
_Deploy Tag:_ `vX.X.X`

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#372](https://github.com/ZTL-ARTCC/Current_Website/issues/372) | [#373](https://github.com/ZTL-ARTCC/Current_Website/pull/373) | NA |
| [#351](https://github.com/ZTL-ARTCC/Current_Website/issues/351) | [#369](https://github.com/ZTL-ARTCC/Current_Website/pull/369) | `auto_support_events (for autorun)
| [#322] (https://github.com/ZTL-ARTCC/Current_Website/issues/322) | [#375](https://github.com/ZTL-ARTCC/Current_Website/pull/375) | NA |

**Deploy Notes**

**New Features in Deploy**
- Automates support events for neighboring artccs (must be approved by EC before being published)
- Feature toggle `auto_support_events` controls automatic runs of the SupportEvents:UpdateSupportEvents task
- New task SupportEvents:UpdateSupportEvents to run the support event fetcher
- New logic for visit requests, visit requests now will update if the request is < 90 days old. New row is added when request by CID is > 90 days old

**Bug Fixes in Deploy**
- Adds error handling to training ticket email routine
- Visit requests now reflect when the request was last updated when viewed. 
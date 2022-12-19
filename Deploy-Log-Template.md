# Deploy Log Template
Create a new page and call it `XXXXXXXX Deploy Log` (where XXXXXXXX is the date without the "/"), and include the following body. After creating the log for a current deploy, link it in the [deploy logs page](https://github.com/ZTL-ARTCC/Current_Website/wiki/Deploy-Logs) to prevent duplicates. As soon as a deploy can be made without any issues, remove the "BLOCKED" from the head of the section. If there are any issues in master or anything that does not get accepted after being merged into master, the deploy should be marked as blocked by adding that "BLOCKED" back to the head.

```markdown
# XX/XX/XXXX Deploy Log - BLOCKED
_Deploy Tag:_ `vX.X.X`

**Block Reason**  
Remove this once a deploy is unblocked.

**Stories Deployed**
| Story        | PR        | Toggle |
| ------------ | --------- | ------ |
| [#StoryNumber](https://github.com/ZTL-ARTCC/Current_Website/issues/StoryNumber) | [#PRNumber](https://github.com/ZTL-ARTCC/Current_Website/pulls/PRNumber) | `toggle_name` |

**Deploy Notes**
* Any additional information

**New Features in Deploy**
* Any new features users should be aware of that is included in this deploy

**Bug Fixes in Deploy**
* Any bug fixes that occur in this deploy that users should be aware of
```
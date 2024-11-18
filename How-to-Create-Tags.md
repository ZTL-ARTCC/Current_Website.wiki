### _All tags and releases should be created using the `create-release` action. This page is retained for **reference only**._

<details>
<summary>How to Create Tags</summary>
To create a tag and push it to the remote master, use the following commands locally:

```bash
$ git checkout master && git pull
$ git tag -a "TAG_NAME" -m "TAG_DESCRIPTION"
$ git push --tag
```

_EXAMPLE:_
```bash
$ git checkout master && git pull
$ git tag -a "v2022.09.26" -m "Deploy 09/26/2022"
$ git push --tag
```
</details>
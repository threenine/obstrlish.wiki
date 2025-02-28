Create a tag that matches the version in the manifest.json file.

```shell
git tag -a 1.0.1 -m "1.0.1"
git push origin 1.0.1
```
* `-a` creates an [annotated tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging#_creating_tags).

* `-m` specifies the name of your release. _For Obsidian plugins, this must be the same as the version._

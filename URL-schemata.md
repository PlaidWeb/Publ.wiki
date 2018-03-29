## Routing rules

* `/<path:category>/<int:id>-<slug>`: check if slug and category match entry id; if no, redirect to canon URL, if yes, render
* `/<path>/<int:id>`, `/<int:id>`: redirect to canon URL
* `/<path>/`: render category `index` template
* `/<path>/<name>`:
    * check if `path/name` is a directory; if so, redirect to `/path/name/`
    * check if `path` has template `name`; if so, render it as a category template
    * check if `path/name` shows up as a legacy URL; if so, redirect to entry's canonical URL

For any that take an `<int:id>`, first check if that maps to an external URL, and if so, just redirect there immediately.

In all cases:

* redirect preserves URL query params
* category templates use URL query params to pre-restrict the entry query
* all query params get passed along to whatever template handles the rendering

## Query parameters

* `before=N`: only show entries before entry id N
* `start=N`: only show entries >= entry id N
* `date=YYYY[MM[DD]]` or `date=YYYY_WW`

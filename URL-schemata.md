## Routing rules

* `/<path:category>/<int:id>-<slug>`: check if slug and category match entry id; if no, redirect to canon URL, if yes, render
* `/<path>/<id>`, `/<id>`: redirect to canon URL
* `/<path>/`: render category `index` template
* `/<path>/<name>`:
    * check if `path/name` is a directory; if so, redirect to `/path/name/`
    * check if `path` has template `name`; if so, render it as a category template
    * check if `path/name` shows up as a legacy URL; if so, redirect to entry's canonical URL

In all cases:

* redirect preserves URL query params
* category templates use URL query params to pre-restrict the entry query
* all query params get passed along to whatever template handles the rendering

## Query parameters

* `before=N`: only show entries before entry id N
* `start=N`: only show entries >= entry id N
* `date=YYYY[MM[DD]]` or `date=YYYY_WW`

## Category object

* Request entries based on:
    * count
    * date range
    * tag restrictions
    * only in exact category (defaults to recursive otherwise)
        * come to think of it, recursion can be handled by a LIKE query on the category path :)
* Request next/previous entry after current range

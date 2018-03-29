## Database contents

The database *only* exists for indexing purposes

* Entries
    * ID (integer)
    * Category (path, indexed - can do exact match or `category == "path" or category LIKE "path/%"` for recursion)
    * Status (published, draft)
    * Type (entry, page)
    * Publish Date
* Images
    * path
    * md5
    * mtime

TODO: tags?

## Content ingestion

Occurs at startup, and also uses [watchdog](https://pypi.python.org/pypi/watchdog) to monitor for changes. This will handle both HTML/markdown and image content.

Every time we scan the change queue:

1. For each file:
    * Is it HTML or markdown?
        * If a file has an ID, immediately add/update that id's info in the entry database
        * If the file has no ID or is missing any other vital header (e.g. date), save it for the fixup queue
    * Is it an image?
        * If it's not in the image database or the mtime mismatches, update the md5 hash and mtime
2. Run through the fixup queue:
    * Missing ID? Assign one
    * Missing date? Use file's ctime
    * Rewrite the file with all the corrections, and if the ID was assigned, add it to the database

Don't try to delete items from the database at this point; we can mark them Gone (or simply delete them) if the underlying content is missing when we try to retrieve it.

Questions:

* Do we want to do automatic Last-Updated? If so, should it always map to the file's mtime, or can we override it?
> It feels like if there's a Last-Updated header it should use that, otherwise it should use the mtime. Don't rewrite file content based on this, as it's unnecessary and also leads to bad dependency loops with active file editors

* For image files do we track renditions beyond seeing if they exist on the filesystem?
> Probably not.

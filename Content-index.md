## Database contents

The database *only* exists for indexing purposes; all actual entry data is retrieved from the source file at entry-load time (except otherwise specified)

* Entry
    * ID (integer)
    * content file path (including extension)
    * Category (path as string - can do exact match or `category == "path" or category LIKE "path/%"` for recursion)
        * this will be inefficient for large sites; see FUTURE section
        * but then again the size of the category data is still pretty tiny compared to the rest of the content it's serving up so mayyyyybe I don't care?
    * Status (published, draft)
    * Type (entry, page)
    * Publish Date
    * slug text (precomputed to make entry retrieval/redirection simpler/faster)
    * Redirect-To header (same)
* Legacy URL paths
    * Points to new canon URL path (so dangling ones stay around and just 404, I guess)
* Image
    * path
    * md5
    * mtime
    * width, height

### Future

* Tags: simple `<id,tag>` tuple, with a foreign key relation into the entries or something
* Category: can simply store the known pathnames (indexed) and then do `path == "path" or path LIKE "path/%"` to get a list of category IDs to search for in a `UNION` or whatever
* These will need some periodic garbage collection (simply delete anything where there's no entries that match it)

## Content ingestion

Occurs at startup, and also uses [watchdog](https://pypi.python.org/pypi/watchdog) to monitor for changes. This will handle both HTML/markdown and image content.

Every time we scan the change queue:

1. For each file:
    * Is it HTML or markdown?
        * If a file has an ID, immediately add/update that id's info in the entry database
        * If the file has no ID or is missing any other vital header (e.g. date), save it for the fixup queue
    * Is it an image?
        * If it's not in the image database or the mtime mismatches, update the md5 hash and mtime
    * Is it a URL mapping file?
        * just update the legacy URL table from here, then
2. Run through the fixup queue:
    * Missing ID? Assign one
    * Missing date? Use file's ctime
    * Rewrite the file with all the corrections, and if the ID was assigned, add it to the database

Don't try to delete items from the database at this point; we can mark them Gone (or simply delete them) if the underlying content is missing when we try to retrieve it.

Questions:

* Do we want to do automatic Last-Updated? If so, should it always map to the file's mtime, or can we override it?
> It feels like if there's a Last-Updated header it should use that, otherwise it should use the mtime. Don't rewrite file content based on this, as it's unnecessary and also leads to bad dependency loops with active file editors

* Do we really want to rewrite a file for a missing Date, or just default to the ctime?
> ctime can't really be trusted in a git deployment context; if we don't fix the date at publication time, then any modifications to the file will cause a redeployment to absorb the mtime as the date. Thus, rewriting the file with the guess at Date follows the principle of least surprise

* For image files do we track renditions beyond seeing if they exist on the filesystem?
> Probably not.

## Content ingestion

Occurs at startup, and also uses [watchdog](https://pypi.python.org/pypi/watchdog) to monitor for changes. This will handle both HTML/markdown and image content.

Sequence of events at startup:

1. Scan for html/markdown files that are in the content store
    * If a file has an ID, immediately add/update that id's info in the database
    * If the file has no ID or is missing any other vital header (e.g. date), save it for the fixup queue
2. Check all database entries to see if their source file is there (in the case of a persistent database)
    * If the file is there but has no ID, put it in the fixup queue
    * If the file isn't there, delete it from the database (or mark it Gone for HTTP error purposes?)
3. Run through the fixup queue:
    * Missing ID? Assign one
    * Missing date? Use file's ctime
    * Rewrite the file with all the corrections, and if the ID was assigned, add it to the database

For images the process is simpler; the id is just the file's path

1. If the file is already in the database and the mtime matches, skip it
2. If the file is not yet in the database or the mtime doesn't match, scan the file and store its md5
3. Files that were in the database but weren't scanned get deleted or whatever (doesn't really matter)

Questions:

* Do we want to do automatic Last-Updated? If so, should it always map to the file's mtime, or can we override it?
> It feels like if there's a Last-Updated header it should use that, otherwise it should use the mtime. Don't rewrite file content based on this, as it's unnecessary and also leads to bad dependency loops with active file editors

* For image files do we track renditions beyond seeing if they exist on the filesystem?
> Probably not.

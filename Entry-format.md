The actual content files are either .md or .html files with RFC2822-style headers. The following headers may be declared:

* Author
* Title
* ID - the item ID (if missing, the system generates one and rewrites the file with it; see [[Content index]])
* References - if this is in reference to another URL (i.e. is a reblog or whatever); there can be multiple of these
* Redirect-To - if this page should just immediately redirect to another URL (e.g. for content aggregation purposes)
* Date - the publication date (defaults to file's ctime)
* Status - draft, published (defaults to published)
* Type - entry, page (defaults to entry)
* Last-Modified - the time the page was last modified (defaults to file's mtime)
* Tags - comma-separated list of tags (gets parsed as an array for the template); there can be multiple of these as well
* Category - the category of the entry (defaults to file's dirname)

File format:

    Header: ...
    Header: ...

    Entry preamble/main text/whatever

    ~~~~~

    Entry extended text (stuff after the "cut")

### Future considerations

* Named/multiple cuts? (LJ-style)


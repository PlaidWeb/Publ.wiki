The actual content files are either .md or .html files with RFC2822-style headers. The following headers are used by Publ itself:

* Title - defaults to the file's basename (minus extension) if not present
* Slug - the URL slug to use; defaults to a normalized form of the title if not present
* ID - the item ID (if missing, the system generates one and rewrites the file with it; see [[Content index]])
* References - if this is in reference to another URL (i.e. is a reblog or whatever); there can be multiple of these
* Redirect-To - if this page should just immediately redirect to another URL (e.g. for content aggregation purposes)
* Date - the publication date (defaults to file's ctime, and rewrites the file if it was missing); this should be in a format that is parseable by [python-dateutil](https://dateutil.readthedocs.io/en/stable/), with a strong preference toward ISO-8601
* Status - draft, published (defaults to published)
* Type - entry, page (defaults to entry)
* Last-Modified - the time the page was last modified (defaults to file's mtime)
* Tags - comma-separated list of tags (gets parsed as an array for the template); there can be multiple of these as well
* Category - the category of the entry (defaults to file's dirname)
* Path-Alias - an aliased path that should redirect to this entry (e.g. legacy mapping)

Any other header may also be arbitrarily declared and used by the templates; for example, a template may use an `Author` or a `Disqus-ID` or the like.

File format:

* One or more header lines, declaring the headers from above
* One or more blank lines
* The entry's above-the-fold content
* Optionally, a `~~~~~` followed by the entry's below-the-fold content

```
Title: This is an entry
Date: 2018/04/01 00:00:00
Path-Alias: /some/old/url.php

Entry preamble/main text/whatever

~~~~~

Entry extended text (stuff after the "cut")
```

### Future considerations

* Named/multiple cuts? (LJ-style)
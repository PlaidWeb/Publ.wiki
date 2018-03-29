All templates are given a category object at render time. The entry template is also given an entry object.

## Category object

* Pathname
* Metadata object (provided using the `meta.json` file in the template directory; should be lazy-loaded)
* Request entries based on:
    * count
    * date range
    * tag restrictions
    * exact category vs. recursive vs. specific other category (defaults to this exact category?)
    * publish-date in the past (for scheduled posts)
    * include drafts? (defaults to no, obviously)
    * type (default to entries, can also get pages)
* Request next/previous entry after current range
* Request parent category
* Request subcategories (one level or fully recursive)
* Request specific category by name

## Entry object

* All item headers (normalized to lowercase)
    * TODO: how do we handle headers with multiple instances? (references, legacy URL, etc.)
* Date in various pagination formats (`year`, `month`, `day`, `week`) - useful for date-based archive pagination
* `getPrevious(recurse,content)/getNext(recurse,content)` - next or previous entry, perhaps recursing into subcategories, perhaps retrieving the actual content. (Mostly to be used for pagination, in which case we only need the index data.)
* Entry content

Anything that isn't stored in the index should be lazy-loaded.

## Template files

Template mapping occurs with the following procedure, starting from the category's directory in the templates directory:

1. If the exact filename exists, return that
2. Check to see if the filename exists with one of the standard template extensions (html, xml, json), returning that if one matches
3. Go to the parent directory and repeat
4. If nothing is found, return a 404 or whatever

The following templates are expected for general operation:

* `index.html` - provides the category's default rendering (NOTE: the request-routing system should redirect requests for the index template back to the category URL itself)
* `entry.html` - provides an individual entry's normal rendering (NOTE: the request-routing system probably shouldn't allow this to be requested at the category level)
* `meta.json` - provides metadata for the category itself (this is never rendered, it is just injected into the category's `meta` property if it exists)

Other templates that I'd expect to be provided (but which aren't strictly necessary unless you opt to reference them in your other templates or whatever):

* `feed.xml` - a syndication feed in whatever format you prefer (you prefer Atom BTW)
* `sitemap.html` - renders a site map with whatever sort of detail you feel like providing at that level

Arbitrarily many templates can exist; the actual extension simply tells the request router what MIME type to return it as.

Also, error codes will check for an associated template (e.g. `404.html`, `403.html`) and render those if present. Such templates get the category object as well as a `path` and `basename` that provide the item's full path and its basename, respectively. Since these template names will end up getting parsed as entry IDs by the request router, no special handling really needs to take place.
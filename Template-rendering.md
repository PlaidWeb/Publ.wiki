## Category object

* Request entries based on:
    * count
    * date range
    * tag restrictions
    * exact category vs. recursive
* Request next/previous entry after current range

## Entry object

* All item headers (normalized to lowercase)
    * TODO: how do we handle headers with multiple instances? (references, legacy URL, etc.)
* `getPrevious(recurse)/getNext(recurse)`

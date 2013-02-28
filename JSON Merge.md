# JSON Merge

# Specifications Used

* [JSON](http://www.json.org/)

# Motivation

GLaDOS [catalogs](Catalog Format v1) use JSON objects.  There is no obligation for the catalog
writer to pretty-print JSON objects or have consistent key orders, but it is intended for catalogs
to be synchronized via version control.  In case of a merge conflict, a text-based merge tool will
probably do the wrong thing (for instance, the reference implementation of GLaDOS puts the entire
JSON object on one line).  To counteract this, it is convenient to have a merge tool.

The JSON merge tool should be useful for other uses outside of GLaDOS.

# Rules

**TODO**

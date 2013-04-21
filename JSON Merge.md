# JSON Merge

# Specifications Used

* [JSON](http://www.json.org/)

# Motivation

Black Forest [catalogs](Catalog Format v1) use JSON objects.  There is no obligation for the catalog
writer to pretty-print JSON objects or have consistent key orders, but it is intended for catalogs
to be synchronized via version control.  In case of a merge conflict, a text-based merge tool will
probably do the wrong thing (for instance, the reference implementation of Black Forest puts the
entire JSON object on one line).  To counteract this, it is convenient to have a merge tool.

The JSON merge tool should be useful for other uses outside of Black Forest.

# Types

This document uses the term *type* to distinguish different JSON values.  A JSON value can be one
of:

* boolean
* number
* string
* array
* object
* null

# Rules

The merge rules are designed to be easy to apply and neutral to schema.  Since this is a 3-way diff,
the three sources of data are referred to as the *old file*, *file A*, and *file B*.  The algorithm
is specified in a recursive manner, so each individual section can be treated as a top-level object.
The rules are applied from top-to-bottom: the first rule that matches is used.

## Simple Pass-through

If the value from File A and the value from File B are equal, then that value is the result,
regardless of the value from *old file*.

## Mismatched Types

If the value from File A and the value from File B are of different types, and one of them is the
same as the value from the old file, then the other value is the result.  For example, if the value
from the old file is `"foo"`, file A's value is `"foo"`, and file B's value is `42`, then the result
is `42`.

If the value from File A and the value from File B are of different types, and both of them differ
from the value in the old file, then it is a *merge conflict*.

## Simple Types: Booleans, Numbers, Strings, and Nulls

If the value from File A and the value from File B are matching simple types and one of them is the
same as the old file's value, then the other file's value is used.

If the value from File A and the value from File B are matching simple types and both of them differ
from the old file's value, then it is a *merge conflict*.

## Array

**TODO**

For now, merge rules are the same as for the simple types.  I'm using arrays as sets in some places,
but they are technically ordered lists, which requires a real differencing algorithm.

## Object

If the value from File A and the value from File B are both objects, then:

Let the *added keys* of a file's value be the set of keys that are present in the object that are
not present in the old file's object.  Similarly, let the *removed keys* of a file's value be the
set of keys that are not present in the object that were present in the old file's object.  If
the old file's value is not an object, then the *added keys* set is all the keys in the file's value
and the *removed keys* set is empty.

* For each key that is present in both File A's object and File B's object, apply the merge rules to
  the values.  If the key does not exist in the old file (or the old file's value is not an object),
  then use `null` as the old file's value.

* For each key in File A's added keys that is not present in File B's object, copy File A's value to
  the result object.  Similarly, for each key in File B's added keys that is not present in File A's
  object, copy File B's value to the result object.

* For each key in File A's removed keys that is present in File B's object: if File B's sub-value is
  equal to the old file's sub-value, then omit the key from the result, otherwise the value of the
  key is a *merge conflict*.  Similarly for keys in File B's remove keys for keys present in File A.

# Query Syntax

    query := choice+
    choice := primary ("OR" primary)*
    primary := "-" atom
             | atom
    atom := TOKEN
          | "tag:" TOKEN
          | "(" query ")"
    TOKEN := [^-\s()][^\s()]*

# Algorithm

* Combinations of primaries (i.e. queries and choices) can be evaluated concurrently.
* The `-` (negation) operator is handled by performing the atom search, and then getting the
  complement of the short names in the catalog's list.  All results are given a relevance of 1.0.

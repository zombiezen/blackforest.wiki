# Catalog Format (Version 1)

# IDs

GLaDOS IDs are 72-bit (9-byte) unsigned integers, encoded as Base64.  The two non-alphanumeric
characters -- 62 and 63 -- are `-` (hyphen) and `_` (underscore), respectively.  This is the
alternate encoding specified in RFC 4648. Because the IDs are 9-byte entities, there is no need for
padding characters.

An example:

    0x6f5d5dcc6b3849089d == "b11dzGs4SQid"

# File Structure

    catalog
    ├── catalog.json
    ├── projects
    │   ├── amethyst.json
    │   └── glados.json
    └── version.json

# version.json

`version.json` must be present in every catalog.  For this version of the specification,
`version.json` must contain a JSON object with the key `version` and the value `1`.

    :::javascript
    {"version": 1}

# catalog.json

TBD

# Project Files

Each project file (a file inside the `projects` directory) will be stored as a JSON object.

## Example Project

    :::javascript
    {
        "id": "b11dzGs4SQid",
        "shortname": "glados",
        "name": "GLaDOS",
        "description": "Giant Library and Distributed Organizing System",
        "tags": ["go", "http", "os", "tools"]
    }

# Catalog Format (Version 1)

# IDs

GLaDOS IDs are 72-bit (9-byte) unsigned integers, encoded as Base64.  The two non-alphanumeric
characters -- 62 and 63 -- are `-` (hyphen) and `_` (underscore), respectively.  Because the IDs
are 9-byte entities, there is no need for padding characters.

An example:

    0x6f5d5dcc6b3849089d == "b11dzGs4SQid"

# File Structure

    catalog
    ├── catalog.json
    ├── projects
    │   ├── amethyst.json
    │   └── glados.json
    └── version.json

# Project Files

Each project file (a file inside the `projects` directory) will be stored as a JSON object.

## Example Project

    #!javascript
    {
        "id": "b11dzGs4SQid",
        "shortname": "glados",
        "name": "GLaDOS",
        "description": "Giant Library and Distributed Organizing System",
        "tags": ["go", "http", "os", "tools"]
    }

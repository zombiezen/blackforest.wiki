# Catalog Format (Version 1)

# Specifications Used

* [JSON](http://www.json.org/)
* [RFC 3339](http://tools.ietf.org/html/rfc3339): Timestamps
* [RFC 4648](http://tools.ietf.org/html/rfc4648): Base64 encoding

# IDs

Black Forest IDs are 72-bit (9-byte) unsigned integers, encoded as Base64.  The two non-alphanumeric
characters -- 62 and 63 -- are `-` (hyphen) and `_` (underscore), respectively.  This is the
alternate encoding specified in RFC 4648. Because the IDs are 9-byte entities, there is no need for
padding characters.

An example:

    0x6f5d5dcc6b3849089d == "b11dzGs4SQid"

# Short Names

Every project has a short name, which is unique inside the catalog, but may change over time,
whereas the ID of a project does not.  A short name must be a non-empty string consisting only of
ASCII alphanumeric characters, hyphens, and underscores.

# File Structure

    catalog
    ├── catalog.json
    ├── catalog.lock
    ├── projects
    │   ├── amethyst.json
    │   └── blackforest.json
    └── version.json

# version.json

`version.json` must be present in every catalog.  For this version of the specification,
`version.json` must contain a JSON object with the key `version` and the value `1`.

    :::javascript
    {"version": 1}

# catalog.json

The catalog object

## Schema

* `id_to_shortname`: A mapping of IDs to short names.

## Operations

### Modifying the Catalog

The catalog is designed to be readable by many processes, but only modifiable by one process.  To
perform any changes in the catalog directory, a process should first create a `catalog.lock` file.
Its contents are unimportant.

### Renaming a Project

A rename should ensure consistent reads throughout the process.

1. Copy the project from the source file to destination file (the destination short name should not
   exist)
2. Rewrite the catalog to update the `id_to_shortname` mapping
3. Delete the source project file

## Example Catalog

    :::javascript
    {
        "id_to_shortname": {
            "b11dzGs4SQid": "blackforest"
        }
    }

# Project Files

Each project file (a file inside the `projects` directory) will be stored as a JSON object.

* `id`: The project's unique ID.  This identifier should not change, even across name and short name
  changes.  Must not be empty.
* `shortname`: The project's unique, readable identifier.  This should be unique inside of the
  catalog, but it can change.  Must not be empty.
* `name`: The project's human-readable name.  Must not be empty.
* `description` (optional): A human-readable description about the project.  Its format is
  unspecified, but it is expected to be plain text.
* `tags` (optional): A list of string tags.
* `homepage` (optional): URL for the project
* `catalog_time`: A RFC3339-formatted timestamp of when the the project was added to the catalog.
* `create_time`: A RFC3339-formatted timestamp of when the the project was created.
* `vcs` (optional)
    * `type`: One of `"cvs"`, `"svn"`, `"hg"`, `"git"`, `"bzr"`, `"darcs"`
    * `url` (optional): upstream VCS URL
* `per_host` (optional): Each key is a host key, and the values are objects with these keys:
    * `path` (optional): The path to the project, which may either reference the project's root
      directory, or the file, if the project consists of a single file.

## Example Project

    :::javascript
    {
        "id": "b11dzGs4SQid",
        "shortname": "blackforest",
        "name": "Black Forest",
        "description": "Giant Library and Distributed Organizing System",
        "tags": ["go", "http", "os", "tools"],
        "homepage": "https://bitbucket.org/zombiezen/blackforest",
        "catalog_time": "2013-02-07T10:51:13-08:00",
        "create_time": "2013-02-07T10:51:13-08:00",
        "vcs": {
            "type": "hg",
            "url": "https://bitbucket.org/zombiezen/blackforest"
        },
        "per_host": {
            "wheatley": {"path": "/usr/src/notamoron"}
        }
    }

# Extending the Catalog

Catalog writers are encouraged to retain unrecognized keys in a JSON object, but are not required to
do so.  The recommended way to add new data to projects and new data types is by creating new
directories that reference the projects' IDs.

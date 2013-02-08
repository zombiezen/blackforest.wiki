# Goals

* Get to code from any computer (accessibility)
* Search all code (code reuse)
* Keep backed up (preservation)
* Sharing with others
* Common namespace (`go get zombiezen.com/go/...`)

# Problems to Address

* Should everything be on Bitbucket?
* What about tools that need specific directory structure (Eclipse, GOPATH, etc.)?
* External source code?
* Other version control systems?
    * Subversion
    * Git
    * Bazaar
* Backup strategy?
* Environments?
* Easy to start new projects
* Sandbox for messing around with new ideas
    * Promote sandbox to project?

# Proposals

* Database with web UI to catalog projects
    * Storage?
    * Might be nasty on disk
    * Complex, requires custom software
    * How to sync?
    * Could provide lightweight issue tracking, etc.
    * API s.t. shell tool could cd directly to project
    * More flexible directory structure
* Better directory structure
    * Simple
    * roughly equivalent to now
    * Eclipse, GOPATH still a concern
    * External source code is a mess
    * No way to tell what’s backed up

# Components to Catalog

* Project schema
    * Short Name
    * Display Name
    * Description
    * Tags (language, category, etc.)
    * Version control system
    * Publish settings
    * Is external? (might be one of the tags)
    * Per-host
        * Root directory
        * Possible init scripts
* Project catalog is stored as version-controlled JSON files
    * Possible JSON merge tool needed
    * Load in-memory for longer sessions
* VCS Interface
    * Get upstream URL
    * Is up-to-date?
    * Push/pull
* Publishing
    * Send to Bitbucket
    * Send to GitHub
    * Send to zombiezen.com

# Tools

* csearch

<!-- vim: set ft=markdown et ts=8 sts=4 sw=4 tw=100: -->

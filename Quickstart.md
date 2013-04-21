# Quickstart Guide

This document assumes you have moderate experience with a \*nix terminal environment.

# Using Vagrant

This project includes a [Vagrant](http://www.vagrantup.com/) configuration that automatically
downloads all dependencies and runs a Black Forest web server on port 10710.

    :::bash
    $ vagrant up

(Easy, right?)

# Without Vagrant

As stated in the README, you should have [Go 1.0](http://golang.org/) installed and your
[GOPATH](http://golang.org/doc/code.html#GOPATH) should be set up.

    :::bash
    # download and install Black Forest
    $ go get bitbucket.org/zombiezen/blackforest
    # create your catalog
    $ export BLACKFOREST_PATH="$HOME/blackforest" BLACKFOREST_HOST="$(hostname)"
    $ blackforest init
    # (optional) put your catalog under version control
    $ cd $BLACKFOREST_PATH
    $ hg init
    $ hg add
    adding catalog.json
    adding version.json
    $ hg commit -m "create catalog"
    # create your first project
    $ blackforest create -tags=foo,bar Baz
    $ blackforest ls
    baz
    $ blackforest show Baz
    Baz
    ID:       -Te0AgQpWmEt
    Tags:     bar, foo
    Created:  Feb 21 2013 2:53PM
    Added On: Feb 21 2013 2:53PM

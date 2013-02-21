# Quickstart Guide

This document assumes you have moderate experience with a \*nix terminal environment.
As stated in the README, you should have [Go 1.0](http://golang.org/) installed and your
[GOPATH](http://golang.org/doc/code.html#GOPATH) should be set up.

    :::bash
    # download and install GLaDOS
    % go get bitbucket.org/zombiezen/glados
    # create your catalog
    % export GLADOS_PATH="$HOME/glados" GLADOS_HOST="$(hostname)"
    % glados init
    # (optional) put your catalog under version control
    % cd $GLADOS_PATH
    % hg init
    % hg add
    adding catalog.json
    adding version.json
    % hg commit -m "create catalog"
    # create your first project
    % glados create -tags=foo,bar Baz
    % glados ls
    baz
    % glados show Baz
    Baz
    ID:       -Te0AgQpWmEt
    Tags:     bar, foo
    Created:  Feb 21 2013 2:53PM
    Added On: Feb 21 2013 2:53PM

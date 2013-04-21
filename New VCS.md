# Adding a VCS

The `vcs` package is designed to provide a VCS abstraction layer for Black Forest commands.  It is
mostly a matter of creating a type that implements `vcs.VCS` and a type that implements
`vcs.WorkingCopy`.  The `vcs.commandVCS` type does the bulk of the work as long as the command set
is mostly Subversion-like.  Here are the steps for ensuring that the VCS is integrated properly
inside Black Forest:

1. Copy one of the existing VCS implementations and its tests.  The Mercurial VCS is the reference
   implementation, so it's usually a good starting point.

        hg cp vcs/{hg,myvcs}.go
        hg cp vcs/{hg,myvcs}_test.go

2. Replace all instances of the old VCS name with yours and rewrite the tests to ensure it executes
   commands that make sense for your VCS.  Hack until the tests pass.

3. Add your VCS type into the `vcs.OpenWorkingCopy` function's `vcsList` variable.  This ensures
   that your VCS can be auto-detected.

4. Make sure that your VCS has a defined constant in the [Catalog Format Spec](Catalog Format v1).
   If it does not, you will need to add it to the spec, the constants in the `catalog` package, and
   the VCS unit tests in the `main` package.

5. Add your VCS implementation to the `knownVCS` variable in package `main`.

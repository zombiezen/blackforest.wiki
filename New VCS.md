# Adding a VCS

The `vcs` package is designed to provide a VCS abstraction layer for GLaDOS
commands.  It is mostly a matter of creating a type that implements `vcs.VCS`
and a type that implements `vcs.WorkingCopy`, but here are the steps for
ensuring that the VCS is integrated properly inside GLaDOS:

1. Copy one of the existing VCS implementations and its tests.  The Mercurial
   VCS is the reference implementation, so it's usually a good starting point.

        hg cp vcs/{hg,myvcs}.go
        hg cp vcs/{hg,myvcs}_test.go

2. Replace all instances of the old VCS name with yours and rewrite the tests to
   ensure it executes commands that make sense for your VCS.  Hack until the
   tests pass.

3. Add your VCS type into the `vcs.OpenWorkingCopy` function's `vcsList`
   variable.  This ensures that your VCS can be auto-detected.

4. Make sure that your VCS has a defined constant in the [Catalog Format
   Spec](Catalog Format v1).  If it does not, you will need to add it to the
   spec, the constants in the `catalog` package, and the list of valid VCS types
   in the `main` package.

5. The GLaDOS checkout command also uses the VCS layer and does its own lookup.
   Add to the `switch` statement inside `cmdCheckout` to allow checkouts.

If you feel like this is complex, you're not alone.  See issue #34.

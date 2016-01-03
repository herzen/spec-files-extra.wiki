1. Get a S11.3 IPS repo.  (This is not strictly required, since you can use the
official Oracle repo via http, but having it locally speeds things up and
reduces bandwidth.  And even if you don't expect to install many packages once
you are at 11.3, you need to access a repo to install local zones.  Install
gcc-4.8 if it is not already installed.  (This will be used to build 4.9.)

2. Clone Solaris userland gate:

  `hg clone http://hg.java.net/hg/solaris-userland~gate`

3. Install Oracle Solaris Studio 12.4.  (The userland setup script assumes it is
   installed.  You need to register to download it.)  As root, create a symbolic
   link that the setup script expects to find.  (The following commands assume
   that Studio gets installed in /opt/solarisstudio12.4.)

  ```
  mkdir -p /ws/on12-tools/SUNWspro
  cd /ws/on12-tools/SUNWspro
  ln -s ../../../opt/solarisstudio12.4
  ```

4. Run `gmake setup` in the "components" directory, after doing

  `export CANONICAL_REPO=file:///var/share/pkg/repositories/sol-11_3/`

  or whatever.

5. Run `pkg publish` in components/gcc4.

6. Add the repository that was created by the setup script as one of your
publishers.

  `pkg set-publisher -p file:///export/home/av/code/oracle/solaris-userland~gate/i386/repo/`

7. Install the newly created package.

**Digression.** At this stage we run into a problem.  `pkg install gcc-49` will
be rejected, because that ultimately depends on gcc-c-runtime (nightly), which
conflicts with the gcc-c-runtime from our sticky publisher 'solaris'. To boot,
installed incorporation `consolidation/userland/userland-incorporation` also
excludes the gcc-c-runtime we have just built and published.

So we need to create our own userland-incorporation that will allows us to
install our new packages.  First we need to make the solaris repo non-sticky so that we can replace packages in it from our own repository:

```
pkg set-publisher --non-sticky solaris
pkg set-publisher --search-first nightly
```

Next, we need to figure out what changes to make to the userland-incorporation
manifest.  To do this, compare the following two lists:

```
user@diotima:i386$ pkg list -a //nightly/*
NAME (PUBLISHER)                                  VERSION                    IFO
developer/gcc-4/gcc-c++-49 (nightly)              4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-c-49 (nightly)                4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-common-49 (nightly)           4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-gfortran-49 (nightly)         4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-gobjc-49 (nightly)            4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-49 (nightly)                        4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c++-runtime-49 (nightly)   4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c-runtime-49 (nightly)     4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gfortran-runtime-49 (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gobjc-runtime-49 (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-runtime-49 (nightly)       4.9.3-5.12.0.0.0.90.0      ---
```

```
user@diotima:i386$ pkg list -af //nightly/*
NAME (PUBLISHER)                                  VERSION                    IFO
developer/gcc (nightly)                           4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-c++-49 (nightly)              4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-c-49 (nightly)                4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-common-49 (nightly)           4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-gfortran-49 (nightly)         4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-4/gcc-gobjc-49 (nightly)            4.9.3-5.12.0.0.0.90.0      ---
developer/gcc-49 (nightly)                        4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-c (nightly)                     4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-c++ (nightly)                   4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-gfortran (nightly)              4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-gobjc (nightly)                 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c++-runtime (nightly)      4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c++-runtime-49 (nightly)   4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c-runtime (nightly)        4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c-runtime-49 (nightly)     4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gfortran-runtime (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gfortran-runtime-49 (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gobjc-runtime (nightly)    4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gobjc-runtime-49 (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-runtime (nightly)          4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-runtime-49 (nightly)       4.9.3-5.12.0.0.0.90.0      ---
user@diotima:i386$ pkg list -n gcc
```

The packages that appear in the second but not the first list are those which
which the present userlad incorporation is preventing us from installing:

```
user@diotima:i386$ pkg list -af //nightly/* | grep -v 49
NAME (PUBLISHER)                                  VERSION                    IFO
developer/gcc (nightly)                           4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-c (nightly)                     4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-c++ (nightly)                   4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-gfortran (nightly)              4.9.3-5.12.0.0.0.90.0      ---
developer/gcc/gcc-gobjc (nightly)                 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c++-runtime (nightly)      4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-c-runtime (nightly)        4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gfortran-runtime (nightly) 4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-gobjc-runtime (nightly)    4.9.3-5.12.0.0.0.90.0      ---
system/library/gcc/gcc-runtime (nightly)          4.9.3-5.12.0.0.0.90.0      ---
```

To take the first case, the present line referring to it is the following:

`depend facet.version-lock.developer/gcc=true fmri=developer/gcc@4.8.2-0.175.3.0.0.30.0 type=incorporate`

We want to change this to

`depend facet.version-lock.developer/gcc=true fmri=developer/gcc@4.9.3 type=incorporate`

We could write a regex to do this for all relevant packages using sed.  But
since we are not fluent in either of those, we will just edit the file by hand.
Filtering a diff of the original and changed files through `grep 175 | wc -l`
yields 10, so it looks like we didn't miss anything.

Finally, we need to change the publisher in the first line of our manifest from
"solaris" to "nightly".

```
pkgsend -s ~/code/oracle/solaris-userland~gate/i386/repo publish \
	userland-incorporation.p5m

pkg install userland-incorporation
```

If this does not install your new gcc, then install it explicitly.  You are now
ready to use the compiler you have just built.  A "mediated" link should have
been created to it in `/usr/bin`.

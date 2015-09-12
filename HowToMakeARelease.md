This page will discuss how to build a release.
Please bear us, we'll update this page while preparing the Milestone A release.

## Building packages with dynamic library dependencies
Linux: just type:
 * `make clean`
 * `pushd i18n`
 * `./tbe_levels_i18n.sh`
 * `popd`
 * `make`
 * `make package`

This should result in 4 packages in the `build` directory:
 * `.deb`    <- for Debian and Ubuntu systems
 * `.rpm`    <- for Fedora, Red Hat, CentOS, Opensuse and Suse systems
 * `.sh`     <- for local installation (e.g. in your home directory) self-extracting archive
 * `.tar.gz` <- tarball for local installation (e.g. in your home directory)

For Mageia Linux, please refer to their package repository: it's in there!!!


## Building static packages
todo

## Building installers
todo


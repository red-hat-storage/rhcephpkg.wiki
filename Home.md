Comparison between RPM development and DEB development
======================================================

Binary packages: .rpm and .deb
------------------------------
These are similar: A single file with some metadata and a payload.

Source packages: .src.rpm and .dsc (+ tarballs)
-----------------------------------------------
With RPMs, there is a single file, a "source RPM", .src.rpm. This file format is identical to binary RPMs.

With DEBs, there are several files that compose a package source. There is a .dsc file (plaintext with package metadata), plus an ".orig" tarball (the upstream tarball). In the the `3.0 (quilt)` Debian packaging format, there is also a ".debian" tarball.

Repository creation: createrepo and reprepro
--------------------------------------------
With RPMs, we copy all the files to a directory on disk, and then run "createrepo _path/to/rpm/files_". For example, `createrepo .` indexes all the RPMs in the current working directory and writes the metadata to "repodata". There is no distinction between indexting SRPMs or binary RPMs. There is no distinction between "el6" or "el7" RPMs. createrepo is simple and treats them all the same.

With DEBs, the reprepro tool is more complicated. It uses an internal Berkley database on disk to track state (Apt does not require this DB, it's solely a reprepro implementation detail). You must configure a repository definition first, a plaintext file at `conf/distributions`, describing the repository's overall metadata (like "Codename: trusty" or "Codename: xenial"). Instead of indexing .debs in a giant directory in-place, you run `reprepro includedeb` to copy a .deb file from somewhere else on disk into the location where you're constructing the repository. There is also a distinct command to include the source bits (`reprepro includedsc`).

Repository clients: yum and apt-get
-----------------------------------
An in-depth comparison is on the Yum wiki, http://yum.baseurl.org/wiki/apt2yum
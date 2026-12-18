# FreeImage Linux external-build formula

Builds the ca2 FreeImage 3.17.0 sources and eight codec libraries from the
sibling ca2 imaging projects. The formula uses the checked-out imaging
sources and disables selection of system FreeImage codecs.

Run from this directory after bootstrapping the Jammy SDK at the project
root. A host patchelf on PATH is required for standalone closure staging.

```sh
cmake --preset linux-release
cmake --build --preset linux-release
cmake --install build/linux-release
```

The preset installs headers in install/include and shared libraries in
install/binary. The Jammy loader verifies the staged library set. The
closure includes zlib, libstdc++, and libgcc_s alongside FreeImage and its
codecs. Glibc and its ELF interpreter remain host-provided. The ELF
dependency manifest records provider paths and SHA-256 checksums.

The top-level application build uses the freeimage_build target and
places FreeImage and its codecs beside the executable.

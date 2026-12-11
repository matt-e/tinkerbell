# bmclib, patched

A copy of basetenlabs/bmclib at commit
23ffe07cff066bf2e774670f44ee9ab21f8203b8 (branch virtual-media-insert-keep),
without its tests, test fixtures, examples and .github. go.mod replaces
github.com/bmc-toolbox/bmclib/v2 with this directory. Drop the copy and the
replace once bmclib upstream has InsertVirtualMedia.

To update it, from a bmclib clone:

    rm -rf third_party/bmclib/* && git -C <bmclib> archive <commit> |
      tar -x -C third_party/bmclib --exclude=.github --exclude=fixtures \
        --exclude=examples --exclude='*_test.go'

then restore this file and run `go mod tidy`.

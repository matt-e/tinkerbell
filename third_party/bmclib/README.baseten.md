# bmclib, patched

A copy of matt-e/bmclib at commit
34bf0691c26b0133650cd8eadebba33f0c303c6b (branch virtual-media-slot),
without its tests, test fixtures, examples and .github. go.mod replaces
github.com/bmc-toolbox/bmclib/v2 with this directory. Drop the copy and the
replace once bmclib upstream has SetVirtualMediaSlot.

To update it, from a bmclib clone:

    rm -rf third_party/bmclib/* && git -C <bmclib> archive <commit> |
      tar -x -C third_party/bmclib --exclude=.github --exclude=fixtures \
        --exclude=examples --exclude='*_test.go'

then restore this file and run `go mod tidy`.

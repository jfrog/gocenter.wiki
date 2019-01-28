# Using `goc` (Recommended)

## Why

The official Go client resolves dependencies from a single remote repository set by the `GOPROXY` environment variable and doesn't support fallback to other module or source repositories. So if a dependency isn't stored in the repository set by `GOPROXY`, the build fails (see [this issue and the associated pull request to fix it in a future version of Go](https://github.com/golang/go/issues/26334)).

## Using `goc`

To use `goc`, install the `goc` binary and use it as a replacement for your `go` client. `goc` is a thin wrapper for the `go` command, so all the commands work in exactly the same way, but the resolution of modules will be attempted against GoCenter first. For example, `goc build` (as you would run `go build`).

## Installing `goc`

* For more information about `goc` and how to install it, please see the `goc` [README page](https://github.com/jfrog/goc).
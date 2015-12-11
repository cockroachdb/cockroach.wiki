# Static Build With `musl`

[musl](http://www.musl-libc.org/) is an implementation of `libc`. When linking against it instead of `glibc` (on Linux systems), a completely static binary can be produced with some caveats.

1. This has not been tested (for correctness or performance)
1. The `netgo` build tag must be used (`musl`s resolver does not work in some situations).
1. Use the following settings:

```
 CC = /usr/local/musl/bin/musl-gcc
 # `-v` so warnings from the linker aren't suppressed.
 # `-a` so dependencies are rebuilt (they may have been dynamically
 # linked).
 GOFLAGS += -a -v
 LDFLAGS += -extldflags '-static'
```

See #3413 and referenced commits for tracing the work done on this. It was abandoned since linking `glibc` dynamically seemed acceptable. It is very [unwise to try to link `glibc` statically](https://github.com/golang/go/issues/13470).
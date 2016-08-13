This post will walk you through the steps of compiling and running CockroachDB on a Raspberry Pi. While we were able to get the database running on a Pi, we can make no guarantees that it does not contain hidden bugs, because we do not officially support the ARM family of architectures or 32-bit CPU architectures in general. See https://github.com/cockroachdb/cockroach/issues/8179 for more on this issue. As such, your mileage may vary.

## Hardware/Software Specs (others may work)

**Model**: Raspberry Pi 1 Model B

**Architecture**: ARMv6 (32-bit)

**CPU**: 700 MHz single-core ARM1176JZF-S

**Memory**: 512 MB (shared with GPU)

**OS**: Raspbian Jessie

**Storage**: 8 GB

## Steps

#### 1. Download Golang
We are going to be compiling CockroachDB from source on the Raspberry Pi itself to avoid having to deal with cross compilation, so our first step is to get the Go toolchain up and running. Download and install the [ARMv6 archive](https://golang.org/dl/), and then follow the [installation instructions](https://golang.org/doc/install). Note that at the time of writing this, go version 1.7.x is required to compile CockroachDB. 

After this step, you should have a working GOPATH.

#### 2. Download CockroachDB's source
This is accomplished by running `go get -d github.com/cockroachdb/cockroach` in your GOPATH.

#### 3. Modify backtrace-labs/go-bcd to work around missing error code

The need for this step is contingent on https://github.com/golang/go/issues/16682.

For an unknown reason, the system error number for `PR_SET_PTRACEER_ANY` is missing for the `+build arm,linux` variation of the `sys/unix` package. This will cause the `backtrace-labs/go-bcd` to fail during compilation on the Raspberry Pi. To work around this, change the conditional compilation tag at the top of `github.com/backtrace-labs/go-bcd/bcd_sys_unsupported.go` from

```
// +build !linux
```

to 

```
// +build !linux arm
```

Also, add the following line to the top of `github.com/backtrace-labs/go-bcd/bcd_sys_linux.go`

```
// +build !arm
```

#### 4. Modify a few constants that assume a 64-bit architecture
In `storage/engine/rocksdb.go` there are two identical lines which both say:
```
const maxLen = 0x7fffffff
```
These constants are used to specify the maximum length array that Go will allow. This maximum length is 2^31, because the length must fit inside a signed 32-bit integer. However, because we are working on a 32-bit architecture, these arrays will exceed the size of the memory address space. To address this, we can just reduce the constant values by replacing them with:
```
const maxLen = 0x7fffff
```

#### 5. Modify RocksDB compiler flags

CockroachDB's [cgo package wrapping RocksDB](https://github.com/cockroachdb/c-rocksdb) uses a compiler flag that is not available to our Pi's version of g++. Luckily, it is [safe](https://github.com/facebook/rocksdb/issues/810) to simply remove this flag. 

In `github.com/cockroachdb/c-rocksdb/cgo_flags.go` replace the line
```
// #cgo CXXFLAGS: -std=c++11 -fno-omit-frame-pointer -momit-leaf-frame-pointer
```
with
```
// #cgo CXXFLAGS: -std=c++11 -fno-omit-frame-pointer
```

Thanks to [@linuxerwang](https://github.com/linuxerwang) for pointing this out in https://github.com/cockroachdb/cockroach/issues/6091.

#### 6. Increase available RAM

Compiling and linking Go programs (especially big ones like CockroachDB) can take up more memory than we have available by default on the Raspberry Pi, so we need to work around this. First download more RAM at http://downloadmoreram.com/. This will allow you to download and installing extra RAM into your Raspberry Pi, all for free. However, some people have had problems with this, so if that doesn't work, follow the next two steps.

##### Configure Memory Split

The Pi we used came with 512mb of memory which was shared between the video subsystem and the main processor. To assist during the compilation, we adjusted this memory split in favor of the main processor by using the `raspi-config` utility. 

```
sudo raspi-config
```

This will open up a configuration tool. Go to `Advanced Options`, then `Memory Split`, and give the GPU 64mb of memory instead of 128mb. After this, go to `Ok`, `Finish`, and you will be prompted to reboot your Pi. Go ahead and reboot.

##### Increase Raspberry Pi's Swapfile Size

By default the Raspbian distribution comes with a 100mb swapfile. This is on the small side, so we increase this size to 1024mb. To do this, we will change the configuration in the file */etc/dphys-swapfile*:

```
sudo vim /etc/dphys-swapfile
```

The default value in Raspbian is:

```
CONF_SWAPSIZE=100
```

We will need to change this to:

```
CONF_SWAPSIZE=1024
```

Then we need to stop and start the service that manages the swapfile own Rasbian:

```
sudo /etc/init.d/dphys-swapfile stop
sudo /etc/init.d/dphys-swapfile start
```

When this is complete, we should be able to verify that the swap size has increased by running the command `free -m`.

Because swapping on flash-based memory is generally considered bad, you might want to reset this swapfile size after completing the compilation.

#### 7. Compile using the standard system allocator
If we tried to compile CockroachDB now, we would run into a large number of warnings. By default, CockroachDB chooses to replace the standard glibc memory allocator with [jemalloc](http://www.canonware.com/jemalloc/), and these warnings are coming from our `cockroachdb/c-jemalloc` package. While the warnings may be safe to ignore, we can compile CockroachDB with the standard allocator instead using the command:
```
make build TAGS='stdmalloc'
```

If all goes well, CockroachDB should successfully compile and we will be left with a `cockroach` binary. You now have a distributed database running on your Raspberry Pi! We can now start a local cluster by following the steps listed here https://www.cockroachlabs.com/docs/start-a-local-cluster.html.

If we're feeling ambitious, we can even copy this binary to other Raspberry Pi's and create a Raspberry Pi [cluster](https://www.cockroachlabs.com/docs/manual-deployment.html).

### Helpful Sources

- http://dave.cheney.net/2012/09/25/installing-go-on-the-raspberry-pi
- https://www.bitpi.co/2015/02/11/how-to-change-raspberry-pis-swapfile-size-on-rasbian/
- https://www.cockroachlabs.com/docs/
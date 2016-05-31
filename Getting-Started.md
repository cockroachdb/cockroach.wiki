New user guide to getting productive with CockroachDB on OS X. This assumes a blank machine/nothing is installed.

1. install homebrew

2. install XCODE Command Line Tools, using
`xcode-select --install`

3. Install the following brew packages:
`brew install brew-cask`

`brew install docker git docker-machine`

OS X ships with a git, but it's old. Once you install git via brew,
relaunch your terminal to make sure your git version is up to
date. You can confirm this by typing

`which -a git`

and then making sure that running 'git' matches the highest version of
calling each of those gits individually.

4. Install Go from source, not via their binary, or homebrew.

4a. To install Go from source, download the go1.4 binary into ~/go1.4,
and then download the go1.6 source and follow the instructions to
install it.

4b. After installing go from source, you probably want all the go
tools. Get them with

`go get golang.org/x/tools/cmd/...`

5. Do not clone the cockroach db repository, let go do that for you.
At this point follow CONTRIBUTING.md.

5a. Once you have done this, you can navigate to the directory
(something like `~/work/src/github.com/cockroachdb/cockroach`) and then
reset the remote to your own fork (after you fork cockroach on github)

`git remote rename origin upstream`
`git remote add origin git@github.com:yourgithubusername/cockroach.git`

6. Get docker good to go with
`docker-machine create default --driver virtualbox`

7. You should be good to run `make`!
7a. Run `make acceptance`, which pulls various docker images and runs
more comprehensive tests
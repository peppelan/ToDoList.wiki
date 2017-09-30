# Scope
This page is for guiding you through the project: as I've put quite some stuff in it, I believe it would be more effective if you discover things in the right order. This page serves this purpose.

# Prerequisites
## Go
You should install [Go](https://golang.org/dl/): I've tested this app with 1.9 on a Mac, and 1.8 on a Ubuntu machine; for your information, early versions of Go 1.8 and older won't work for sure because they are missing the definition of some HTTP status codes used in the app.

You should also set the following environment variables: 
- `GOROOT`: Should point to your Go installation (i.e., `/usr/local/go` on Mac, and `/usr/lib/go-1.X` on Ubuntu)
- `GOPATH`: I recommend setting it to the root directory of this project's checkout. 

## Docker
If you want to run the app in a container, you should install any reasonably recent release of [Docker](https://www.docker.com).

If you want to try out some of the fun stuff we'll cover later in this page, you will need Docker of version 1.10.0 or later and [Compose](https://docs.docker.com/compose/install/) 1.6.0 or later
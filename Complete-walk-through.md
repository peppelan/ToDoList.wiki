# Scope
This page is for guiding you through the project: as I've put quite some stuff in it, I believe it would be more effective if you discover things in the right order. This page serves this purpose.

# Prerequisites
## Git
Even though GitHub allows you to get this project as a zip, the "go" tool needs a [Git](https://git-scm.com/downloads) installation to fetch dependencies.

## Go
You should install [Go](https://golang.org/dl/): I've tested this app with 1.9 on a Mac, and 1.8 on a Ubuntu machine; for your information, early versions of Go 1.8 and older won't work for sure because they are missing the definition of some HTTP status codes used in the app.

You should also set the following environment variables: 
- `GOROOT`: Should point to your Go installation (i.e., `/usr/local/go` on Mac, and `/usr/lib/go-1.X` on Ubuntu)
- `GOPATH`: I recommend setting it to the root directory of this project's checkout. 

## Docker
If you want to run the app in a container, you should install any reasonably recent release of [Docker](https://www.docker.com).

If you want to try out some of the fun stuff we'll cover later in this page, you will need Docker version 1.10.0 or later and [Compose](https://docs.docker.com/compose/install/) 1.6.0 or later

# Getting started with the project
## Checking out the project locally
In a directory of your choice, run `git clone --recurse-submodules git@github.com:peppelan/ToDoList.git`: the **`--recurse-submodules`** option will also checkout a [linked project](https://github.com/peppelan/docker-elk) for the fun stuff.

## Building the project
- From the directory where you checked out the project (which from now on I will call `ToDoList`), enter the `src` directory, and run the command `go get -t ./...`: this will take a couple of minutes to get all the dependencies for the project. You will need this step only the first time you build.
- From `ToDoList`, run the command `go build todolist`: this will create an executable called `todolist`

## Running the project
- You can run the executable that has just been created by `./todolist`.
- You can now open your browser at http://localhost:8080 and see a welcome page, or http://localhost:8081 and find the app monitoring information also known as [expvar](https://golang.org/pkg/expvar/).

The first HTTP server, listening at 8080, serves the app's APIs, while the second one is a technical HTTP server for monitoring only.

While opening the former, you should see in the app's console something like:

`2017/09/30 07:20:04 127.0.0.1:56075	GET	/	Index	200 (OK)	29 us`

which logs, in this order:
- *when* a request happens
- *who* made it
- *what* the request was
- *how* it ended in the form of the HTTP response code (also in human readable form)
- *how long* it took to the app to process it.

## Manual testing of the API
When you first started your app, you should have an empty To-Do-List in it: you can verify by querying it via HTTP, for example with the `curl` command:

    $ curl -XPOST "http://localhost:8080/todos"
    {}

then, you can insert a new To-Do:

    $ curl -XPOST "http://localhost:8080/todos" -d '{"name":"Create a To-Do list ReST application", "due":"2017-09-30T23:59:59-01:00"}'

.. and verify it has been created with ID 1:

    $ curl -XGET "http://localhost:8080/todos"
    {"1":{"name":"Create a To-Do list ReST application","description":"","completed":false,"due":"2017-09-30T23:59:59-01:00"}}

you can then update it, for example to mark it as done:

    $ curl -XPUT "http://localhost:8080/todos/1" -d '{"name":"Create a To-Do list ReST application", "due":"2017-09-30T23:59:59-01:00","completed":true}' 

... and verify it has been updated:

    $ curl -XGET "http://localhost:8080/todos"
    {"1":{"name":"Create a To-Do list ReST application","description":"","completed":true,"due":"2017-09-30T23:59:59-01:00"}}

or delete it:

    $ curl -XDELETE "http://localhost:8080/todos/1"

... and verify it is no longer there

    $ curl -XGET "http://localhost:8080/todos"

## Automated testing
The very same sequence that you just run, is automated in `ToDoList/src/acceptance_tests/crud.go`: you can quickly run it with the provided utility script:

    $ ./run_acceptance_tests.sh 
    ok      command-line-arguments  0.007s

In addition to this, a more in-depth testing, also comprehensive of error codes checking, is implemented at unit-tests level - which you can run from the `ToDoList` folder with:

    $ go test todolist
    ok      todolist        0.009s

## Containerized deployment
The project comes with a [Dockerfile](https://github.com/peppelan/ToDoList/blob/master/Dockerfile) to let you build a Docker image that runs the app.

For this purpose, you can run the utility script:

    $ ./build_docker.sh

this script will compile the app and create a Docker image `to-do-list:latest` that embeds it.

The resulting docker image has a small footprint (less than 16 Mb) and embeds all the metadata that is needed for running the application smoothly (exposed ports, default startup command).

Once the image is built, you can also run it - make sure you have stopped the app before this:

    $ ./run_docker.sh
    to-do-list
    a9e2d200f379535de1d8bfd2610bf8638a9252a3c5252153f39c6f9a8f721564

and at this point you should see the container running:

    $ docker ps
    CONTAINER ID        IMAGE               COMMAND               CREATED             STATUS              PORTS                              NAMES
    a9e2d200f379        to-do-list          "/usr/bin/todolist"   27 seconds ago      Up 26 seconds       0.0.0.0:8080-8081->8080-8081/tcp   to-do-list

and you can go through the manual testing again if you like, or more simply run again the automated acceptance tests:

    $ ./run_acceptance_tests.sh
    ok      command-line-arguments  0.006s

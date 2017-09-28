To **build** a docker image containing the project, just run `./build_docker.sh`. This script will:
- run the unit tests
- build the application
- create a Docker image for the application and tag it as `to-do-list:latest`.

To **run** the docker image, just run `./run_docker.sh`: this script will create a Docker container that runs the project.
With this command, the application is deployed in its simplest configuration: in-memory database.

To **run acceptance tests** once you have the container running, just run `./run_acceptance_tests.sh`: this script will instantiate a tester application that will test the ReST interface of the running app.

To **run a full build/test iteration**, just run `./full_build_and_test.sh`. This script will call other scripts to:
- run the unit tests
- build the code
- run the application in a container (in-memory database)
- execute acceptance tests on it

this script is mostly useful for running a full non-regression check before pushing changes.
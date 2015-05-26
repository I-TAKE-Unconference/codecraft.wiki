# Building

Building the project from the command line is straight-forward.

Just navigate to the directory where you cloned the project and run
    
    gradle build

The build will download dependencies, compile and run tests.


# Running from the command line

The project is configured with a Spring Boot Application so it can be run directly from the command line using the Spring Boot Gradle plugin, running:

    gradle bootRun

The embedded `jetty` engine will run on [localhost, port 8080](http://localhost:8080)
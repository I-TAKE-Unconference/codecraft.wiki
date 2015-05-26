# Setting up your development environment

This page will guide you through setting up the development environment needed to collaborate on building CodeCraft.

CodeCraft uses [Gradle](https://gradle.org/) to manage dependencies, the build process, and IDE integration. This allows us to collaboratively develop with whatever development environment you prefer, although working together using the same environment will make things go faster. 

The recommended IDE is [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/). If you choose to use a different IDE, you are more than welcome to do so, just don't commit your IDE specific files to source control.

## Getting down to business

### 1. The Java Platform
As we're building a system using the Java platform, the most important requirement of the development environment is having a Java SE Development Kit installed. 
The flavor used will be Java 8 so you'll need to install the [Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

For Ubuntu you can use this [short guide about installing via the webup8team PPA](http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa/).

**Checking for correct setup and version**
To check that everything is as it should, including correct paths, open up a terminal and run:

*java -version*

    java version "1.8.0_45"  
    Java(TM) SE Runtime Environment (build 1.8.0_45-b15)  
    Java HotSpot(TM) 64-Bit Server VM (build 25.45-b02, mixed mode)

*javac -version*

    javac 1.8.0_45

Version numbers may vary, although having 1.8 as the main version number should suffice.

### 2. Build automation and dependencies
We'll be using [Gradle](https://gradle.org/) for build automation and dependency management.

You can download it directly from the website - [https://gradle.org/](https://gradle.org/).

More info on setting up Gradle can be found in [their installation guide](https://docs.gradle.org/current/userguide/installation.html).

**Checking for correct setup and version**
To check that Gradle is set is as it should, open up a terminal and run:

*gradle -version*

    ------------------------------------------------------------
    **Gradle 2.3**
    ------------------------------------------------------------

    Build time:   2015-02-16 05:09:33 UTC
    Build number: none
    Revision:     586be72bf6e3df1ee7676d1f2a3afd9157341274

    Groovy:       2.3.9
    Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
    JVM:          **1.8.0_45 (Oracle Corporation 25.45-b02)**
    OS:           Windows 8.1 6.3 amd64

The version numbers that matter are the Gradle version and the version of the JVM available to Gradle.

### 3. Version control

CodeCraft is hosted on GitHub so you'll need [git](https://git-scm.com/).

If you're using Windows, you can grab either [git](https://git-scm.com/download/win), [msysgit] (https://msysgit.github.io/) or [GitHub for Windows](https://windows.github.com/).

On a Mac, grab [git](http://git-scm.com/download/mac) or [GitHub for Mac](https://mac.github.com/).

On a Linux box, you can use your package manager, check-out the Linux notes on the git Linux download page for install [instructions for every distribution] (https://git-scm.com/download/linux).

### 4. IDE

The recommended IDE is [IntelliJ IDEA Community Edition 14](https://www.jetbrains.com/idea/).

If you feel that working with your own IDE will make you more productive, it's OK. Any IDE with Gradle integration will do.


### 5. Done

That's about it. Using an automated build and dependency management has its advantages. One of them is that the development environment gets really, really simple.

Other aspects worth noting:

1. **There's no standalone application server** - the development environment doesn't contain a standalone application server. We will use an embedded web container - [jetty](https://eclipse.org/jetty/), which is installed and configured by Gradle, as part of the build process.

2. **There's no standalone database** - the development environment doesn't contain a standalone database server so there's no need to install one. We will use an embedded relational database - [HyperSQL](http://hsqldb.org/), which is installed by Gradle and configured as part of the application runtime.

3. **The code is continuously integrated** - code is built and tested on every commit using [Travis CI](https://travis-ci.org/) 

4. **The production environment is separated** from the development environment both in terms of configuration and infrastructure. The production environment deploys the result of the Travis CI build and uses a PostgreSQL database and nginx web server.


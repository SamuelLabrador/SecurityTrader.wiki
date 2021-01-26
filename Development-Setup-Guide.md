# Development Setup Guide

## Table of Contents
* [Server](#server)
    * [Prerequisites](#prerequisites)
    * [Running the Server](#running-the-server)
    * [Running Unit Tests](#running-unit-tests)
* [Webapp](#webapp)
    * [Prerequisites](#prerequisites-1)


## Server
### Prerequisites
* [OpenJDK 8](https://openjdk.java.net/install/)
* [SBT v1.4.6](https://www.scala-sbt.org/download.html)
* [Intellij - Community Edition](https://www.jetbrains.com/idea/download/#section=windows)

### Running The Server
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Server_
1. Type the command `sbt run`
    * To verify that the server is running, click this [link](http://localhost:9000/docs/swagger-ui/index.html?url=/assets/swagger.json#/)
    * The link takes you to the API Documentation, provided by the server.
1. Press `Enter` to kill the server

### Running Unit Tests ###
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Server_
1. Type the command `sbt test`
    * The unit tests will execute
    * If you want to run a specific test: `sbt "testOnly *SpecifcTest"`
1. Press `Ctrl + c` to kill the web server


## Webapp
### Prerequisites
* [NodeJs LTS](https://nodejs.org/en/)

### Running the Webapp
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Webapp/StubGeneration/_
1. Run the _generate_ script
1. Change directory to _SecurityTrader/Webapp/webapp_
1. Run the command `npm install`
1. Run the command `ng serve`
    * Open this [link](http://localhost:4200) in a web browser

### Running Unit Tests ###
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Webapp/StubGeneration/_
1. Run the command  `ng test`
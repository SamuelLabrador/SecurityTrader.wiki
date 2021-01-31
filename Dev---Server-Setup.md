## Contents ##
* [Prerequisites](#prerequisites)
* [Running the Server](#running-the-server)
* [Running Unit Tests](#running-unit-tests)
* [Learning Server](#learning-server)

## Prerequisites ##
* [OpenJDK 8](https://openjdk.java.net/install/) JDK, not JRE!
* [SBT v1.4.6](https://www.scala-sbt.org/download.html)
* [Intellij - Community Edition](https://www.jetbrains.com/idea/download/#section=windows)

## Running The Server ##
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Server_
1. Type the command `sbt run`
    * To verify that the server is running, click this [link](http://localhost:9000/docs/swagger-ui/index.html?url=/assets/swagger.json#/)
    * The link takes you to the API Documentation, provided by the server.
1. Press `Enter` to kill the server

## Running Unit Tests ##
1. Open a terminal in the root project
1. Change directory to _SecurityTrader/Server_
1. Type the command `sbt test`
    * The unit tests will execute
    * If you want to run a specific test: `sbt "testOnly *SpecifcTest"`
1. Press `Ctrl + c` to kill the web server

## Learning Server ##

### Framework ###
The server component is built using the [Scala - Play Framework](https://www.playframework.com/). A good starting point would be to play around with their Play Framework [tutorials](https://www.playframework.com/documentation/2.8.x/Introduction). You don't need a good grasp of every concept. I would just focus on _Controllers_. In my opinion, the best way to learn is by just going in and picking up a story.

### Actors ###
Another important feature of the server component are actors. Basically, they provide a lot of useful benefits for our application (ie scaling, reducing problem complexity, and high reliability). Check out this quick [tutorial](https://www.scala-lang.org/old/node/242) on actors. 

### Scala ###
Scala has a steep learning curve, but is a very powerful language when understood. Here are some Scala [tutorials](https://www.tutorialspoint.com/scala/index.htm) to get you started.
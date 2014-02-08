Vert.x is a lightweight application platform for JVM, WildFly is the most popular JavaEE application server, so how they can talk to each other? The answer is the JCA resource adapter. In this document, I will show some examples on how to use the Vertx JCA resource adapter to set up a bridge for Vert.x and WildFly to make them understand each other.
 


  First, clone the vertx-resource-adapter codes, and checkout to a stable tag, like: '1.0.2'
> git clone https://github.com/gaol/vertx-resource-adapter

> cd vertx-resource-adapter

> git checkout 1.0.2

  Then run the command to build all examples:

> ./gradlew clean build -Dexamples

  You can skip the tests by:

> ./gradlew clean build -Dexamples -PskipTest

  After building completed, you will get the following archives:

* ra/build/libs/vertx-resource-adapter-1.0.2.rar

This is the main resource adapter archive, the deployment to WildFly will not activate since there is no deployment descriptor in it(especially for the jndi binding), so that user can specify their own configurations.

* build/etc/wildfly-ra-sample.cli

This is the scripts used to activate the resource adapter for WildFly. Users can edit the scripts to add/update configurations before running it.

* examples/web/build/libs/web-1.0.2.jar

This is a Vert.x module to show a page how the client JavaScript can talk with SockJS Server and MDB

The SockJS server in the server side will listen on address: 'sockjs-server-address'

This module will be deployed to Vert.x platform.

* examples/mdb/build/libs/mdb-1.0.2.jar

This is a Message Driven Bean(MDB) example, which listen on address: 'inbound-address'

This MDB will be deployed to WildFly

* examples/jsp/build/libs/jsp-1.0.2.war

This is a simple JavaEE web application, which is used to send messages to arbitrary address within the cluster.

This archive will be deployed to WildFly.

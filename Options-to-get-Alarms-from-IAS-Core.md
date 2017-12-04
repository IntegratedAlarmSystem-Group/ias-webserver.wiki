The webserver, developed using Python, should receive a series of alarms from the IAS Core to be able to send organized results to the display application to show information to the operators.
To be able to receive the alarms from the core, were considered the following options:

1. Http request posts from a Java application to the webserver
2. Read the kafka (or another system) queue directly from Python
3. Use of a Java object from Python
4. Send messages from the kafka (or another system) queue to the webserver using websockets, considering an implementation of a Java class, developed in the IAS Core

Evaluating potential performance and maintenance problems, special emphasis was placed in the last option with a current development of a Java application which can send messages to the webserver using a websocket implemented using jetty. The remaining options were discarded, having in consideration the second choice as a possible alternative, if required.
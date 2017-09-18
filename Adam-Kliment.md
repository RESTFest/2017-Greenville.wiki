Adam is the creator of [Dredd](http://github.com/apiaryio/dredd) - the lanugage agnostic API testing framework. Adam is a BDD, specification by example and contract-driven development enthusiast, passionate about developer experience. 

Formerly an engineer at [Apiary](http://apiary.io), now a product manager on the [API Platform](https://cloud.oracle.com/api-platform) team at Oracle.

>  I don't usually code — but when I do, I do it test-first.


[Github `@netmilk`](http://github.com/netmilk) | 
[Twitter `@ntmlk`](http://twitter.com/ntmlk) | 
[LinkedIn](https://www.linkedin.com/in/adamkliment)


<img src="https://raw.githubusercontent.com/netmilk/identity/master/IMG_0048.PNG" width="200">


## Stack day demo: Subscribe to the API design programatically

In my presentation I'd like to present my approach to achieving sustainable and breakless integrations by contract testing of API server and client in Continuous Integration.

In the first part of my presentation, I'm going to use [Dredd](http://gihhub.com/apiaryio/dredd) - the API testing framework and show you hands-on how to make sure the API specification never gets out of sync with the API server implementation.

In the second part, I'd like to present a concept of testing API clients with a [validating mock](http://github.com/netmilk/apiary-mock) so the client implementation never gets out of sync with the API design the server implements.


## Stack day discussion: Client <> API specifiction <> Server lifecycle

Life is all rainbows and ponnies when the server code, generated API description and even the clients live in one repoository owned by one team and they are deployed to one single environment. But it gets pretty complex and complicated when you want to start designing your APIs first, they eventualluy depend on each other and you deploy them to miltiple environments - ideally often and continuosly. Not to mention all the people involved, all the already existing processes and legacy code and infrastructure.

I'd like to try summarize all the moving parts in this puzzle and invoke a discussion to hear all the possible experience and opinions you have.

## 5in5 [RESTFul JSON](http://restfuljson.org)
Addink links to your JSONs the pragmatical way.

## 5in5 [API Constitutions](http://github.com/apiaryio/constitutions)
How to write a sustainable API Style Guide collaboratively

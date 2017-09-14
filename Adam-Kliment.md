Adam is the creator of [Dredd](http://github.com/apiaryio/dredd) - the lanugage agnostic API testing framework and a passionate BDD, specification by example and contract-driven development enthusiast. Fromerly an engineer at [Apiary](http://apiary.io), now a product manager on the [API Platform](https://cloud.oracle.com/api-platform) team at Oracle.

>  I don't usually code — but when I do, I do it test-first.


[Github `@netmilk`](http://github.com/netmilk) | 
[Twitter `@ntmlk`](http://twitter.com/ntmlk) | 
[LinkedIn](https://www.linkedin.com/in/adamkliment)


<img src="https://raw.githubusercontent.com/netmilk/identity/master/IMG_0048.PNG" width="200">


## Stack day demo: Subscribe to the API design programatically

In my presentation I'd like to present my approach how to achieve sustainable and breakless integrations by contract testing of API server and client in Continuous Integration.

In the first part of my presentation, I'm going to use [Dredd](http://gihhub.com/apiaryio/dredd) - the API testing framework and show you how to make sure the API specification never gets out of sync with the API server implementation.

In the second part, I'd like to present a concept of testing API clients with a [validating mock](http://github.com/netmilk/apiary-mock) so the client implementation never gets out of sync with the API design the server implements.


## Stack day discussion: Clients <> API specifiction <> Servers lifecycle

Life is all rainbows and ponnies when the server code, generated API description and even the clients live in one repoository owned by one team and they are deployed to one single environment. But it gets pretty complex and complicated when you want to start designing your APIs first, they eventualluy depend on each other, you have multiple API server implementation and you deploy them to miltiple environments - ideally often. Not to mention all the people involved, already existing processes and legacy code and infrastructure.

I'd like to summarize all the moving parts in this puzzle, share my ideas, invoke a discussion and hear all the possible experience and opinions you have.


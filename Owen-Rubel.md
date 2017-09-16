## Owen Rubel

Owen Rubel is an original team member of Amazon (95-98) and the creator of API Chaining(tm). He also solved the 'architectural cross cutting concern' (and coined the phrase) caused by the API Pattern in distributed architectures. Currently Owen is finishing up a project at the High Performance Computing Team at the University of Washington.

 * https://github.com/orubel
 * https://www.linkedin.com/in/orubel/

## Proposed Talks

### Api Chaining (tm) - [StackDay](StackDay)
API Chaining is a process invented by Owen Rubel in early 2013 that allows users to chain apis like one would a monad wherein the output from one call acts as the input to the next. But the secret to API Chaining is that it uses ONE REQUEST/RESPONSE for all the calls.

No system can do this because when doing the redirect to the next call in the chain, they must issue a redirect which causes an additional request/response to be issued. 
(see https://www.programmableweb.com/news/just-because-github-has-graphql-api-doesnt-mean-you-should-too/analysis/2016/09/21)

But through proper API abstraction, we will show how to do API chaining
* **Slides -** [https://www.slideshare.net/bobdobbes/api-chainingtm](https://www.slideshare.net/bobdobbes/api-chainingtm)

### The New API Pattern -[Featured-Talk](Featured-Talk)
The original API Pattern was designed in the 1970's for centralized architectures and was never designed for Distributed systems. This is because it binds its communication logic and/or data with business logic. As such it creates an 'architectural cross cutting concern' causing issues like dropped threads, duplication, entanglement, lack of synchronization, raised privileges, etc.

The New API Pattern solves this by abstracting the communication layer from the business logic so that I/O can be shared and synchronized across all services in your architecture.

We will demo how you can do this, how it reduces code and improves speed and scale as well as solving above issues.
* **Slides -** [https://www.slideshare.net/bobdobbes/apiworld2-redux](https://www.slideshare.net/bobdobbes/apiworld2-redux)
* **Plugin -** [https://github.com/orubel/Beapi-API-Framework](https://github.com/orubel/Beapi-API-Framework)
* **Implementation -** [https://github.com/orubel/beapi_backend](https://github.com/orubel/beapi_backend)

### IOT API Management Framework Demo - [StackDay](StackDay)
What if every IOT device could be an API Management server with CORS, Token management, Role management, JSON/XML parsing, etc. Well it's here!

I'll be demo'ing a FULL FEATURED Java API Management framework on an out of the box:

* Raspberry Pi
* TinkerBoard

Come check out what can be done on the tiniest architectures.
* **Slides -** [https://www.slideshare.net/bobdobbes/beapi-api-framework](https://www.slideshare.net/bobdobbes/beapi-api-framework)
* **Plugin -** [https://github.com/orubel/Beapi-API-Framework](https://github.com/orubel/Beapi-API-Framework)
* **Implementation -** [https://github.com/orubel/beapi_backend](https://github.com/orubel/beapi_backend)


### Why to AVOID AWS API Gateway and Lambdas - [FiveInFive](FiveInFive)
At the beginning of their launch, I was brought in to consult with the API manager for the AWS API Gateway team and talk to them about their NEW tools. They wanted to ask me my opinion and analysis. 

This talk is a brief overview of the analysis I gave to them, that they agreed was correct (from an internal view) and that external sources have since confirmed.
* **Slides -** [https://www.slideshare.net/bobdobbes/why-to-avoid-aws-gateway-lambdas-when-building-apis](https://www.slideshare.net/bobdobbes/why-to-avoid-aws-gateway-lambdas-when-building-apis)
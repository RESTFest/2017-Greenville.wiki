## Owen Rubel

Owen Rubel is an original team member of Amazon (95-98) and the creator of API Chaining(tm). He also solved the 'architectural cross cutting concern' (and coined the phrase) caused by the API Pattern in distributed architectures. Currently Owen is finishing up a project at the High Performance Computing Team at the University of Washington.

 * https://github.com/orubel
 * https://www.linkedin.com/in/orubel/

## Proposed Talks

### Api Chaining(tm)
API Chaining is a process invented by Owen Rubel in early 2013 that allows users to chain apis like one would a monad wherein the output from one call acts as the input to the next. But the secret to API Chaining is that it uses ONE REQUEST/RESPONSE for all the calls.

No system can do this because when doing the redirect to the next call in the chain, they must issue a redirect which causes an additional request/response to be issued.

But through proper API abstraction, we will show how to do API chaining

### The New API Pattern
Description soon to come

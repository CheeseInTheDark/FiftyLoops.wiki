# FiftyLoops

### What is it?

FiftyLoops gives you two things:

* An extension of Thread which executes one function repeatedly until interrupted
* A functional interface for you to implement, providing the function a thread loops over

The thread extension class will always execute the function it's given at least once.  There is a waitForDeath method which can be called to have another thread wait until the thread exits.

### How do I use it?

Add www.jmlproductions.net/artifacts as a repository.

The jar can be pulled in using net.jmlproductions:fifty-loops:latest
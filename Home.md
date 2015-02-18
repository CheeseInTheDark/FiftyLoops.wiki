# FiftyLoops

### What is it?

FiftyLoops gives you two things:

* LoopingThread, an extension of Thread which executes one function repeatedly until interrupted
* A functional interface which you can implement and then pass in as the function for LoopingThread to execute

The thread extension class will always execute the function it's given at least once.  There is a waitForDeath method which can be called to have another thread wait until the thread exits.

### How do I use it?

Add www.jmlproductions.net/artifacts as a repository.

The jar can be pulled in using net.jmlproductions:fifty-loops:latest
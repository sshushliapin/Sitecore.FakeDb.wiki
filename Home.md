### What is it?

Sitecore FakeDb is an isolation framework for Sitecore. It enables unit testing for areas that are not unit testable from the first look (e.g. static classes) or require significant efforts to create and maintain (e.g. a content tree).

The term *unit test* is often misunderstood in Sitecore world. There are numerous articles that describe how to configure "unit tests" but those tests require database connection or even Web runner which makes them integration tests. There is nothing bad in this kind of tests, they are just for another purpose. Sitecore FakeDb sets goal to allow writing tests which could correspond to the definition given by [Roy Osherove](http://artofunittesting.com/definition-of-a-unit-test/) in "The Art Of Unit Testing":

> A good unit test is:

> - Able to be fully automated
> - Has full control over all the pieces running (Use mocks or stubs to achieve this isolation when needed)
> - Can be run in any order  if part of many other tests
> - **Runs in memory (no DB or File access, for example)**
> - Consistently returns the same result (You always run the same test, so no random numbers, for example. save those for integration or range tests)
> - **Runs fast**
> - Tests a single logical concept in the system
> - Readable
> - Maintainable
> - Trustworthy (when you see its result, you don’t need to debug the code just to be sure)

### Simple installation
Install a [NuGet](https://www.nuget.org/packages/Sitecore.FakeDb/) package, add license and assembly references and you're ready to write tests.

### Fast
Run hundreds of unit tests in seconds using [NCrunch](http://www.ncrunch.net/).
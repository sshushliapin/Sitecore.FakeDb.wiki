Sitecore FakeDb is an isolation framework for Sitecore. It enables unit testing for areas that are not unit testable from the first look (e.d. static classes) or require significant efforts to create and maintain, such as content tree.

Term *unit test* is often misunderstood In Sitecore world. Sitecore FakeDb sets goal to allow writing unit tests which could correspond to the definition given by [Roy Osherove](http://artofunittesting.com/definition-of-a-unit-test/):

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
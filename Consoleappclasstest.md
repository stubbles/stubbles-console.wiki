# Testing console apps

Having all code required in an app in an app class has a huge advantage: you can create a unit test that makes sure that the whole application with all dependencies can be created. This means you can have a unit test like this:

    /**
     * @test
     */
    public function canCreateInstance()
    {
        $this->assertInstanceOf('example\\app\\MyConsoleApp',
                                {CLASS}::create(\net\stubbles\Bootstrap::getRootPath())
        );
    }

This test makes sure that all dependencies are bound and that an instance of the app can be created. If you also have unit tests for all the logic you created and you run those tests you can be pretty sure that the application will work.

## Tests for apps created with `createConsoleApp`

The unit test created with `createConsoleApp` will already provide three tests:

* One test to make sure the constructor of the app class has an `@Inject` annotation.
* A test that makes sure that the `run()` method returns with exit code 0 after a successful run.
* And finally a test that makes sure that an instance of the app can be created (see above for how this looks like).

From this point on it should be fairly easy to extend this unit test with tests for the logic you implement in your app class.
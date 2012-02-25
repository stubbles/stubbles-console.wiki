# Console app class

The main point for command line applications are their Console app classes. They must extend `net\stubbles\console\ConsoleApp`, and have two purposes:

1. Provide a list of binding modules for the Stubbles IoC mechanism that tells it how to wire the object graph for the whole application.
2. Get the main entry of the logic injected and run it within its `run()` method. Depending on the outcome of the logic it should return a proper exit code, which means 0 for a successful execution and any other exit code for in case an error happened.

For details about the IoC part check the docs about [Apps in Stubbles Core](https://github.com/stubbles/stubbles-core/wiki/Apps-binding-modules)., Generally, understanding the Inversion of Control container in [Stubbles Core](https://github.com/stubbles/stubbles-core/wiki) will help a lot in regard on how to design the further classes in your command line app.

For an example of how a Console app class might look like check [ConsoleAppCreator](https://github.com/stubbles/stubbles-console/blob/master/src/main/php/org/stubbles/console/scripts/creator/ConsoleAppCreator.php), the Console app class behind the `createConsoleApp` script.

## Exit codes

The Console app class' `run()` method should return a proper exit code. It should be 0 if the run was successful, and a non-zero exit code in case an error occurred.

It is recommended to use exit code between 21 and 255 for errors. Exit codes 1 to 20 are reserved by Stubbles Console and should not be used, whereas the upper limit of 255 is a restriction by some operating systems.

### Reserved exit codes

* 1 Returned when `stubcli` was called without the necessary option _-c_.
* 2 Returned when `stubcli` was called with option _-c_ but it had not value.
* 3 Returned when `stubcli` was called but the console app class given with option _-c_ was not found.
* 20 Returned when an uncatched exception occurred during the run of the console app class.

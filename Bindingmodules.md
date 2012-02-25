# Provided binding modules

When compiling the list of binding modules in the `__bindings()` method of your console app class, you can make use of two binding modules provided by Stubbles Console. The `net\stubbles\console\ConsoleApp` class which your own Console app class should extend provides two static helper methods to create those binding modules:

## createConsoleBindingModule()

Creates a binding module that adds bindings for all Stubbles Console classes. This should be used when one of the the features provided by Stubbles Console should be used.

## createArgumentsBindingModule()

Creates a binding module that parses any arguments passed via command line and adds them as bindings to become available for injection. See [[ConsoleAppArguments]] for more detals about parsing command line arguments.


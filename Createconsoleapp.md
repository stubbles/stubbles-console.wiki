# How to create a command line app

In order to ease creation of Console apps Stubbles Console provides a helper script that can create the skeleton of a Console app class, the fitting command line script to call this Console app, and a unit test skeleton for this Console app class.

When in the root directory of your project and Stubbles Console is installed, simply type

    vendor/bin/createConsoleApp

First it will ask you for the full qualified name of the Console app class to create. Type it into the prompt and confirm with enter. There is no need to escape the namespace separator. Second, it will ask you for the name of the command line script which should be created. Type it's name into the prompt and confirm with enter.

After the script run you will find three new files in your application:

* a class in _src/main/php_ with the class name you entered, extending the `net\stubbles\console\ConsoleApp` class.
* a script named after what you typed in second in the _bin_ folder.
* a unit test for the app class in _src/test/php_ with the class name you entered.

At this point the app class, the script and the unit test are already fully functional - they they can be run but of course will do nothing.

From this point you can start and extend the generated class and unit test with the functionality you want to implement.


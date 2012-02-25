# Console app runner script

For each console app there should be a runner script that can be used to execute the console app. When using the `createConsoleApp` script (see [[CreateConsoleApp]]) such a script will be created automatically.

In case no such script exists there is still `stubcli` which can be used to run the console app:

    vendor/bin/stubcli -c example\app\MyConsoleApp

The `stubcli` can run any class that extends from `net\stubbles\console\ConsoleApp`. However, there is a limitation with running the class that way: it can't have an own option named _-c_, as this is already reserved by `stubcli`.

# Command line executor

From time to time it is necessary to run another command line program from within your application. Stubbles Console provides a convenient way to do this via the `net\stubbles\console\Executor` interface. It is recommended to not create the executor instance yourself but to get one injected.

It provides three different ways to run a command line program:

1. `execute($command)`: This will simply execute the given command. If the executor received an [output stream](https://github.com/stubbles/stubbles-core/wiki/Stream-interfaces) beforehand via the `streamOutputTo(OutputStream $out)` method any output of the command is written to this stream.
2. `executeAsync($command)`: This will execute the command, but reading the output of the command can be done later via the returned `CommandInputStream` instance which is a normal [input stream](https://github.com/stubbles/stubbles-core/wiki/Stream-interfaces).
3. `executeDirect($command)`: The will execute the given command, and return its output as array, where one entry resembles one line of the output.

If the executed command returns an exit code other than 0 this is considered as failure, resulting in a `RuntimeException`.

## Redirecting output

If you want to redirect the output of the command to execute you can provide a redirect option  via `redirectTo($redirect)`.

## Examples

Running a command, discarding its output:

    $executor->execute('git clone git://github.com/stubbles/stubbles-console.git');

Running a command and retrieve the output:

    $executor->streamOutputTo($myOutputStream)->execute('git clone git://github.com/stubbles/stubbles-console.git');

Running a command asynchronously:

    $inputStream = $executor->executeAsync('git clone git://github.com/stubbles/stubbles-console.git');
    ... do some other work here ...
    while (!$inputStream->eof()) {
        echo $inputStream->readLine();
    }

Directly receive command output:

    $lines = $executor->executeDirect('git clone git://github.com/stubbles/stubbles-console.git');
    foreach ($lines as $line) {
        echo $line;
    }


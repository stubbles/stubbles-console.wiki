# Reading from and writing to command line

Sometimes there are situations when you need to read from and to write to command line at the same time. That's where `stubbles\console\Console` comes into play. It provides a facade to stdin input stream, stdout and stderr output streams so you have a direct dependency to one class only instead of three. The class provides methods to read and write:

## `prompt($message, $paramErrors = null)`
_Available since release 2.1.0._

Writes a message to stdout and returns a value reader similar to [reading request parameters](https://github.com/stubbles/stubbles-input/wiki/ReadingRequestParameters). In case you need access to error messages that may happen during value validation you need to supply `stubbles\input\ParamErrors`, errors will be accumulated therein under the param name stdin.

## `readValue($paramErrors = null)`
_Available since release 2.1.0._

Similar to `prompt()`, but without a message

## `confirm($message, $default = null)`
_Available since release 2.1.0._

Asks the user to confirm something. Repeats the message until user enters _y_ or _n_ (case insensitive). In case a default is given and the users enters nothing this default will be used - if the default is _y_ it will return `true`, and `false` otherwise.

## `read($length = 8192)`
Reads input from stdin.

## `readLine($length = 8192)`
Reads input from stdin with line break stripped.

## `write($bytes)`
Write message to stdout.

## `writeLine($bytes)`
Write a line to stdout.

## `writeEmptyLine()`
Write an empty line to stdout.

## `writeError($bytes)`
Write error message to stderr.

## `writeErrorLine($bytes)`
Write an error message line to stderr.

## `writeEmptyErrorLine()`
Write an empty error message line to stderr.
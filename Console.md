# Reading from and writing to command line

Sometimes there are situations when you need to read from and to write to command line at the same time. That's where `net\stubbles\console\Console` comes into play. It provides a facade to stdin input stream, stdout and stderr output streams so you have a direct dependency to one class only instead of three. The class provides methods to read and write:

* `read()`: reads input from stdin
* `readLine()`: reads input from stdin with line break stripped
* `write()`: write message to stdout
* `writeLine()` write a line to stdout
* `writeError`: write error message to stderr
* `writeErrorLine`: write an error message line to stderr
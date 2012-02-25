# Parsing command line arguments

Most times a command line app needs arguments to be passed by the caller of the script. When the argument binding module is added to the list of binding modules (see [[BindingModules]]) Stubbles Console will make those arguments available for injection into the app's classes.

## Without special parsing

By default all arguments given via command line are made available as an array and as single values. Suppose the command line call was `./exampleScript foo bar baz` then the following values will be available for injection:

* `@Named('argv')`: the whole array of input values: `array('foo', 'bar', 'baz')`.
* `@Named('argv.0')`: the first value that is not the name of the called script, in this case _foo_.
* `@Named('argv.1')`: the second value that is not the name of the called script, in this case _bar_.
* `@Named('argv.2')`: the third value that is not the name of the called script, in this case _baz_.

Requesting a value that was not passed, e.g. `@Named('argv.3')` in this example, will result in a `net\stubbles\ioc\BindingException`.

## With special parsing

In some cases you need more sophisticated argument parsing. This is also possible:

    self::createArgumentsBindingModule()
        ->withOptions($options)
        ->withLongOptions(array $options)

Using this we can parse arguments like this:

`./exampleScript -n foo -d bar --other baz -f --verbose`

To get a proper parsing for this example the arguments binding module must be configured as follows:

    self::createArgumentsBindingModule()
        ->withOptions('fn:d:')
        ->withLongOptions(array('other:', 'verbose'))

For more details about the grammar for the options check PHP's manual on [getopt()](http://php.net/getopt).

If arguments are parsed like this they become available for injection with the following names:

* `@Named('argv')`: the whole array of input values: `array('n' => 'foo', 'd'=> 'bar', 'other' => 'baz', 'f' => false, 'verbose' => false)`.
* `@Named('argv.n')`: value of the option _-n_, in this case _foo_.
* `@Named('argv.d')`: value of the option _-d_, in this case _bar_.
* `@Named('argv.other')`: value of the option _--other_, in this case _baz_.
* `@Named('argv.f')`: value of the option _-f_, in this case `false`.
* `@Named('argv.verbose')`: value of the option _--verbose_, in this case `false`.

Any value being `false` is due to the fact that PHP's `getopt()` function sets the values for arguments without values to `false`.

Requesting a value that was not passed, e.g. `@Named('argv.invalid')` in this example, will result in a `net\stubbles\ioc\BindingException`.
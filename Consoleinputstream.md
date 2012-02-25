# Reading from command line

In order to read user input from the command line one can use the `net\stubbles\console\ConsoleInputStream`. It is a normal [input stream](https://github.com/stubbles/stubbles-core/wiki/Stream-interfaces) from which can be read.

If you want to get such an input stream injected in your class it is recommended to typehint against `net\stubbles\streams\InputStream` and add a `@Named('stdin')` annotation for this parameter:

    /**
     * receive input stream to read from command line
     *
     * @param  InputStream  $in
     * @Inject
     * @Named('stdin')
     */
    public function __construct(InputStream $in)
    {
        $this->in = $in;
    }


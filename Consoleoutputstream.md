# Writing to command line

To write to the command line there are two possibilities: either write directly to standard out, or write to the error out. Both ways are implemented as an [output stream](https://github.com/stubbles/stubbles-core/wiki/Stream-interfaces).

If you want to get such an output stream injected in your class it is recommended to typehint against net\stubbles\streams\OutputStream and add a `@Named('stout')` or `@Named('sterr')` respectively annotation for these parameters:

    /**
     * receive streams for standard and error out
     *
     * @param  OutputStream  $out
     * @param  OutputStream  $err
     * @Inject
     * @Named{out}('stdout')
     * @Named{err}('stderr')
     */
    public function __construct(OutputStream $out, OutputStream $err)
    {
        $this->out = $out;
        $this->err = $err;
    }


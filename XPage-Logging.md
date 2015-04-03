# Error logging

The error logging methods provide a way of keeping on top of anything that XPage might want to report. Generally any cases where the XPage stack has tried to do something but found things were not exactly as they should be then there will be an entry in the error log. XPage tries to keep going no matter what so if you have done something very wrong this can get a bit bulky.

For a more verbose error log try turning debug mode on.

## get_error_log

This method give you tthe error log as a big fat array. Not the most useful feature outside of debugging your work.
    
## get_last_error

This method returns only the last error that XPage reported.

## flush_error_log

This method returns the entire error log as a big fat array and then unsets the log internally.
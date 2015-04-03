# Error logging

The error logging methods provide a way of keeping on top of anything that XPage might want to report.

## get_error_log

This method give you tthe error log as a big fat array. Not the most useful feature outside of debugging your work.
    
## get_last_error

This method returns only the last error that XPage reported.

## flush_error_log

This method returns the entire error log as a big fat array and then unsets the log internally.
_This page is about the debug features of XPage for logging and errors see [[XPage Logging]]_

# Debugging XPage

There are five methods used for debugging. By default debug mode is set to off. Unless you are tinkering with a custom extension of XPage it is probably best to leave these methods alone.

## debug_mode_report

Reports the status of debug mode to the log stack.
    
## echo_debug_mode_report

This does the same as debug_mode_report except that it also echos the result to the output stream.
    
## toggle_debug

Does exactly what you expect it to do. If debug mode is on it turns it off but if it is off it turns it on.
    
## debug_on

Activates debug mode.
    
## debug_off

Turns debug mode off.
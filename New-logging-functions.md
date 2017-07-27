# Current 

* `g_writeln()`
* `log_message()`
* `LLOGLN()` macro uses `g_writeln()`
* `LLOG()` macro uses `g_write()`
* `DEBUG()` macro uses `g_writeln()` (debug build only)
* `LOG_DBG()` macro uses `log_message(LOG_LEVEL_DEBUG, )` (debug build only)

# New logging functions

Almost all logs should be logged via `log_message()`. 

## Usage of `g_write()`, `g_writeln()`

Limited to using really need to write stdout. Ex. output of `xrdp -h`.
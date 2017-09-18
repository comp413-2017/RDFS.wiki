## RDFS Best Practices
The logging library we are using is [Easylogging++](https://github.com/muflihun/easyloggingpp)

### Named Logging Levels
These are the "named" levels that EL++ provides. Below are the use cases for each level.
* INFO - progress information only
* DEBUG - information useful for developers (block locations, data transfer sizes)
* WARNING - unexpected events
* ERROR - recoverable errors
* FATAL - fatal errors

### Verbose Logging Levels

**For now, don't use verbosity until `feature/logging` branch has been merged to `/develop`**

EL++ has 10 levels (0 - 9) available. Below are the use cases for the levels that we will be using.
* 9: Reserved for performance-tracking

#### Verbose Usage
* `-v` set maximum verbosity (9)
* `--v=<x>` set verbosity level to x (0 - 9)

### A Note About Config Files
Note that the logging file configuration requires a fully qualified path to the logging file, e.g. `/home/vagrant/rdfs/build/etc`
## RDFS Best Practices
The logging library we are using is [Easylogging++](https://github.com/muflihun/easyloggingpp)

### Named Logging Levels
These are the "named" levels that EL++ provides. Below are the use cases for each level.
* INFO
* DEBUG
* WARNING
* ERROR
* FATAL

### Verbose Logging Levels

**For now, don't use verbosity until logging branch has been pushed to 'develop'**

EL++ has 10 levels (0 - 9) available. Below are the use cases for the levels that we will be using.
* 9: Reserved for performance-tracking

### A Note About Config Files
Note that the logging file configuration requires a fully qualified path to the logging file, e.g. `/home/vagrant/rdfs/build/etc`
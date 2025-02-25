# Logging
Logging is a vital component of the plugin and it used throughout nearly every module. It's heavily depended on to notify of errors along with plugin updated, information, and debugging. The logging system is just a class rather than an instantiated object to keep it easy-to-use no matter the place.

## Logging Levels
While using the logger most, if not all, of the methods intake a `LoggingLevel` enum. This defined the colour and prefix of the log and is especially helpful for picking out of large logs or prints and gives meaning to the messages being printed to the console. The options available are the following:
* `WARNING` - Red
* `INFO` - Yellow
* `ERROR` - Dark red
* `DEBUG` - White
* `Success` - Dark Green

## Logging To SDOUT
While STDOUT logging is heavily not suggested as it bypasses all PaperMC suggestions, it is implemented and the `logToSTDOUT` method is available for usage for the time being with the note that is is marked for deprecation.

## Logging A Console Message
Logging a message is made easy using the simple method. The `log` method takes in a `LoggingLevel` enum and a message. Generally, the rule of thumb for the message is that it starts with a capital letter, ends with proper punctuation, and is brief. For the event of logging stacktraces, it's recommended to catch and print the stacktrace as needed. Be sure to align your logging level with your target event trigger!

## Log Initialization, Log Startup, And Log Shutdown
These methods are generally not touched. They simply just call the `log` method with the `INFO` logging level to notify of the initialization, starting, and shutdown of the plugin.

## Version Notifications
These methods are used to notify of version updates or development versions in use. This is to ensure that the plugin is always up-to-date and that versions aren't accidentally being used when it isn't intended.

## Why Make A Custom Class?
A custom logging class just adds uniformity and cuts down on code quantity throughout the codebase. While using Adventure components and everything could work, having control over something like logging levels and colouring in the console just cuts down on code and assists with ease of use. 
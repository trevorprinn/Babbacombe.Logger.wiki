# LogFile

LogFile is the class used to manage writing messages and exceptions to log files, which are simple text files with time stamped messages. The logs can be read while the app is running.

There are two ways of using a `LogFile` object, either writing to it directly, or making it a Trace listener so that any messages written on the Trace object are written to the log. The latter way is generally more convenient, as it doesn't require a piece of code to have access to the LogFile instance to be able to carry out logging.

There are 3 ways of creating a log file object:

1. Using the `LogFile()` constructor.
2. Using the `LogFile.CreateDailyLog()` static method.
3. Using the `LogFile.CreateRollingLog()` static method.

A daily log is one where messages are written to a file named with today's date. If the app runs over midnight, further messages are placed in a new log file.

A rolling log checks the size of the log file when it is opened and, if it is over a max size, moves it to a backup file, after first deleting any existing backup. This was originally written for use in an embedded application running on a machine with limited disk space, to ensure that the space taken up by log files would not grow indefinitely.

Daily logs are probably the most useful for most applications, although the bare constructor can be used to write all messages into a single file.

This is an example of how to create and initialise a daily log file:
```C#
string logFolder = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
    Path.GetFileNameWithoutExtension(Application.ExecutablePath), "Logs");
if (!Directory.Exists(logFolder)) Directory.CreateDirectory(logFolder);
LogFile logFile = LogFile.CreateDailyLog(logFolder);
logFile.IsTraceListener = true;
LogFile.Log("Started: " + Application.ProductVersion.ToString());
```

The `LogFile.Log` static call is a convenient way of writing to Trace, and as the `LogFile` instance has been made a Trace listener it writes the message to the file.

There are several optional parameters that can be set when a log file is created.
- useUtc (defaults to true)  
	Specifies whether the timestamps in the log are in utc or local time. Also controls the date used for a Daily log.
- useMutex (defaults to false)  
	If true, a global mutex is used to lock access to the file. This allows different apps, or different instances of an app, to write to the same log file. It can be left false if only a single app is writing to the file, as internal locking (which is more efficient) is used to control access by multiple threads. 
- autoFlush (defaults to true)  
	If true, the output stream to the log file is flushed to disk after each message is written. Otherwise, the `Flush()` method should be called as required.

The `InstanceId` property can be set to identify a specific instance of an app writing to the file, if necessary. This adds the Id after the time stamp. Alternatively, a separate log file could be created for each instance, with the Id in the name, and this property left blank. 

The `DumpObject()` and static `LogFile.Dump()` methods can be used to log the values of the properties of an object. This simply calls `ToString()` on every non-null property, so for many properties that are themselves objects only the class name will be written.   

Note that if mutexes are used, the same mutex name is used for all instances of `LogFile` on the system, regardless of whether they are writing to the same log file. If several applications need to use the mutex, but are writing to different log files it may be worth parameterising the mutex name and giving each application a separate one.  

## Exceptions during logging

The `LogFile` code traps all unexpected exceptions that occur while logging (it could happen for example, if a log file becomes inaccessible, an invalid format string is sent to LogFile.Log, or getting a property value in a Dump causes an exception) and, in the case any occur, tries to write the exception to the Application Event Log together with the original message that should have been logged, if possible.

One of the parameters required by the EventLog is the source of the error. By default, the Logger will use the name of the Entry Assembly, but this can be overridden by setting the static `LogFile.EventLogSource` property.

On XP, this should be sufficient to allow the Logger to register a source if necessary and write to the Event Log. However, on Vista and later a source can only be defined by an Administrator (a program running as Administrator, rather than a user in the Administrators group). It is generally recommended that the source is registered at installation time by setting a suitable registration key. Sample C# code to do this is:

```C#
using System.Diagnostics;
...
if (!EventLog.SourceExists("MyApp")) EventLog.CreateEventSource("MyApp", "Application");
``` 

or PowerShell can be used:
```
New-EventLog -LogName Application -Source MyApp
```

In either case this has to be done using an app or shell elevated to run as Administrator.

The Logger will ignore any exceptions that occur while trying to write to the Application Event Log. 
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

The `LogFile.Log` call is a convenient way of writing to Trace, and as the LogFile instance has been made a Trace listener it writes the message to the file.

There are several optional parameters that can be set when a log file is created.
- useUtc (defaults to true)  
	Specifies whether the timestamps in the log are in utc or local time. Also controls the date used for a Daily log.
- useMutex (defaults to false)  
	If true, a global mutex is used to lock access to the file. This allows different apps, or different instances of an app, to write to the same log file. It can be left false if only a single app is writing to the file, as internal locking (which is more efficient) is used to control access by multiple threads. 
- autoFlush (defaults to true)  
	If true, the output stream to the log file is flushed to disk after each message is written. Otherwise, the `Flush()` method should be called as required.

The `InstanceId` property can be set to identify a specific instance of an app writing to the file, if necessary. This adds the Id after the time stamp.

The `DumpObject()` and static `LogFile.Dump()` methods can be used to log the values of the properties of an object. This simply calls `ToString()` on every non-null property, so for many properties that are themselves objects only the class name will be written.   
# Babbacombe.Logger

The Babbacombe Logger is a .net 4.5/3.5 dll containing a set of classes useful for trapping, logging, displaying and reporting errors in Windows.Forms applications.

1. **Trapping**  
    The `LastChanceHandler` class adds top level exception handlers that will trap all exceptions that are not trapped elsewhere. 
2. **Logging**  
	The `LogFile` class provides a convenient way of logging status and error messages - it is a Trace Listener, which makes it easy to access anywhere within an application. The `InfoGatherer` class can be used to gather extra debug info from the Forms in the application.
3. **Displaying**  
	The `ListenerListBox` can be used to provide a display of messages within an application.
4. **Reporting**  
	There are two classes based on `LogSender` that allow log files and other diagnostic information to be sent to support staff. `MailLogSender` sends information in zip files by email, using the user's SMTP access. If this is inconvenient, `WebLogSender` can be used instead - this sends the zip files to a website, which can be set up to store them and email them to support staff from there. A form, `FormCollectInfo` is included to show how extra information can be collected from the user and sent in the zip file.

Future plans include using the Babbacombe.SockLib to provide access to Trace messages over TCP/IP.

The library (including a .net 3.5 build) is available from the Babbacombe myget (nuget) feed
https://www.myget.org/F/babbacom-feed/api/v2
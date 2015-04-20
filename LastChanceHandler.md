# LastChanceHandler

The `LastChanceHandler` places error traps that catch any exceptions that are not caught elsewhere in the code. (However, see below for notes on its use with `BackgroundWorker`).

This includes any that occur on background threads, which would otherwise simply terminate the thread. The disadvantage to trapping these is that it is not usually possible for the application to continue running after the trap, but it does give the opportunity to log the error. Accordingly, this should not be used routinely to trap any expected errors in background threads, and they should always trap and log exceptions themselves.

There are two distinct mechanisms for catching exceptions in `LastChanceHandler`, which can be set up in the constructor. One catches uncaught exceptions on the application's main thread, a Thread Trap, and the other catches uncaught exceptions on other threads, a General Trap. The `Traps` enum can be used in the constructor to specify which of these traps to place, the default being both.

At its simplest a last chance handler will trap the exceptions and handle them by logging the exception (by writing to Trace), displaying a message box, and continuing, if possible. This can be achieved simply by adding
```
LastChanceHandler handler = new LastChanceHandler();
```
to the Main routine of the application.

There are `ThreadException` and `GeneralException` events that can be raised to change the behaviour, but it should be noted that handling these (or overridding `OnThreadException` or `OnGeneralException`) will stop all of the default handling occurring.

To retain it, instead use the `MessageLogged` event, or override `OnMessageLogged`. This is raised immediately after the exception has been logged, but before any message boxes are displayed. The event args allow the handler to prevent the message box being displayed, or to force an application exit.

One way to deal with any last chance exceptions is to override the methods (or handle the events) and display a dialogue allowing the user to choose and enter information to send to a support dept. A class derived from `MailLogSender` or `WebLogSender` can then be used to send the information, if the user chooses, which can include log files.

## Trapping errors in a BackgroundWorker

The `LastChanceHandler` mechanism doesn't quite work automatically when used with `BackgroundWorker` objects. By design, the `BackgroundWorker` catches any unhandled exceptions that occur in the `DoWork` event, completes the worker job, and returns the exception in the event args of the `RunWorkerCompleted` event. To ensure that the error is handled, it is necessary to trap the `RunWorkerCompleted` event and throw the exception again. For example:
```
var bw = new BackgroundWorker();
bw.DoWork += bw_DoWork;
bw.RunWorkerCompleted += (s, e) => {
    if (e.Error != null) throw e.Error;
};
bw.RunWorkerAsync();
```
This does have the advantage that the exception ends up being thrown on the thread that the `BackgroundWorker` was created on. As this is usually the UI thread the automatic trap is not likely to force termination of the program. 
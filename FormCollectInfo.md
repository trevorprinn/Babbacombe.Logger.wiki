# FormCollectInfo

Although this form can be used as is, it is really provided as a sample. It can be displayed when an exception occurs to allow the user to add some extra information to the data sent in the zip file. It could also be used when an exception occurs and is trapped by the application.

It is designed to be called in the `MessageLogged` event handler of a `LastChanceHandler` object, in place of the message box that would normally be sent. The constructor takes 2 arguments, the first is a `LogSender` object that will put the rest of the information together, and the other is a flag showing whether the program is going to terminate when the handler completes (because the exception occurred on a background thread). The return value from `ShowDialog()` is `DialogResult.OK` if the program should continue, or `DialogResult.Abort` if it should terminate.

For example:
```C#
var lastChanceHandler = new LastChanceHandler();
lastChanceHandler.MessageLogged += (s, e) => {
	// Log information about the application's forms.
    LogFile.Log(new InfoGatherer().GatherInfo());

	/* Display a form allowing the user to identify themselves, send a screenshot, 
	 * add some notes, and to choose whether to send a log to the support dept at all. */
	using (var ls = new MyLogSender())
	using (var f = new FormCollectInfo(ls, e.Terminating)) {
        e.Terminating = f.ShowDialog() == DialogResult.Abort;
    }
	// Don't display the default message box.
    e.DisplayMessageBox = false;
};

```
One obvious thing a more complete form might do is to save the user's details and reload them next time it appears.

Internally, the form uses the `AddFiles` event of the `LogSender` to add the extra information after `CollateFiles` has been called.
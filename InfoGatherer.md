# InfoGatherer

This class can be used to gather extra debug information from the forms in an application. For example, when an unexpected exception occurs it might be useful to find out which data records a form had open.

By default, an info gatherer will list information about each top-level form and MID child form in the application, including the class and title bar of the form. It will attempt to display them in zorder, with the active form first.

It is more useful, however, if some of the forms have the `IInfoGatherer` interface. This adds the `GatherInfo()` method which they can use to add a string to the information listed about them. An example might be the ID of the record currently being displayed in the form. If more than one line is passed back, the `InfoGatherer` will indent the text, ready for writing to the log, otherwise each form's info will be on one line.

An example of how this might be used to log information is:
```C#
LastChanceHandler lastChanceHandler = new LastChanceHandler();
lastChanceHandler.MessageLogged += (s, e) => {
    LogFile.Log(new InfoGatherer().GatherInfo());
};
```
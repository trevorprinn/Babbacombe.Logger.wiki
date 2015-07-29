# LogSender

Classes derived from `LogSender` can be used to send log files and other diagnostic information to support staff from within an application. There are two abstract classes supplied that send information in different ways:
- WebLogSender   
	Uploads a zip file to a web site, from where it can be forwarded by email.
- MailLogSender  
	Sends an email directly over SMTP, with a zip file attached.

The contents of the zip file are defined by overriding the `CollateFiles()` abstract method. Several methods are included to simplify this. For example:
```C#
protected override void CollateFiles(ZipOutputStream outputStream) {
	// Send info about the environment, similar to that .NET displays for an untrapped exception.
	SendAssemblyInfo(outputStream);
	// Send a file containing a couple of strings.
	SendString(outputStream, "sender.txt", string.format("{0}\r\n{1}", User.Name, User.Email));
	// Send the log files from the last 2 weeks.
	DateTime cutoff = DateTime.Today.AddDays(-14);
	foreach (var file in new DirectoryInfo(logFileLocation).GetFiles("*.log").Where(f => f.LastWriteTime > cutoff)) {
		SendFile(outputStream, file.FullName);
	}
	// Send a stream of data maintained by the application.
	SendStream(outputStream, "AppDataStream.dat", MyApp.GetAppDataStream());
	// Send a screenshot of the primary screen
	SendScreenshot(outputStream);
}
```
Further files can also be added to the zip file by adding a handler to the `AddFiles` event. This event is raised after `CollateFiles` has been called, and is a convenient way to add extra information added by the user (see `FormCollectInfo` for a sample form that can be used or adapted).

If a dialogue is being displayed detailing the error and allowing the user to enter further information (perhaps a `FormCollectInfo`, or something similar) it may be useful to take a screenshot before the form is displayed. In that case a `GrabScreenshot()` call could be added to the constructor of the derived `LogSender`.

The collection of data and sending the zip file are started by calling the `Send()` method.

If the `LogSender` is unable to send the zip file it writes it to a folder, specified by the abstract `FaultFolder` property, and any files saved there can be sent at another time by calling `SendUnsentFiles()`. The Fault Folder is maintained by the Log Sender; it will be created when required and deleted when all the files in it have eventually been sent.

(A Log Sender does not save the zip to disk unless it is unable to send it. Otherwise it is written to a `MemoryStream`, which is used to send it).

## MailLogSender

This class is derived from `LogSender` and sends the zip file as an attachment to an email. To use it, a further class must be derived from it and various properties overridden.

Property|Type|Meaning|Default
--------|----|-------|-------
FaultFolder|string|The folder where unsent zip files are stored|Must be overridden
Recipients|IEnumerable\<string\>|The email addresses to send to|Must be overridden
SmtpServer|string|The name or IP address of the SMTP server<br/>(probably the user's)|Must be overridden
SmtpPort|int|The port number of the SMTP server|25
SmtpUsername|string|The login name for the SMTP server|null (don't use authentication)
SmtpPassword|string|The password for the SMTP server account|null
UseDefaultCredentials|bool|If true, the SmtpUsername is ignored and default windows credentials are used|false
From|string|The email address the email will appear to be from|Must be overridden
Subject|string|The email subject|"Error Report"
Body|string|The email body|"Log Files are attached"
ReplyTo|string|The address in the email's Reply-To header|null (does not set the header)
AttachmentName|string|The name of the zip file attachment|"Report.zip"

Note that when unsent files in the Fault folder are eventually sent the names of the attachments are the names they had in that folder, which are based on the date/time they were generated.

## WebLogSender

There may be difficulties with using a MailLogSender. For example, some users may not know what SMTP settings are, they may use different SMTP servers in different locations, they may not be able to send zip files, their server may be blacklisted regularly etc... A WebLogSender can be used instead to get around this.

This sends the zip file to a web site that has a suitable page set up to handle it. A sample index.php file can be found in the WebFiles folder in the source. This page receives the file, writes it to a specified location on the site, and optionally emails it as an email attachment to an address specified in the page (the email settings are near the top of the php file). The name of the zip file is stored and sent under is based on the date/time it was received at the site and the IP address it was sent from.

**Note** If the sample index.php file, or something similar, is used it must be encoded as ANSI or UTF-8 without BOM. Using UTF-8 encoding will prevent it returning a 500 status if there is an error, and the Logger will think the upload has succeeded. Also, the full url must be specified in FaultReportUrl, because if the server finds the index.php file by default the script will run but it will not see that any files have been uploaded.

This class is also derived from `LogSender`, and to use it a further class must be derived and various properties overridden.

Property|Type|Meaning|Default
--------|----|-------|-------
FaultFolder|string|The folder where unsent zip files are stored|Must be overridden
FaultReportUrl|string|The url of the page that receives the zip files|Must be overridden
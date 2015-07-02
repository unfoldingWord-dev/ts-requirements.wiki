The reporter provide a one stop solution for reporting information, warnings, and errors in the application.

##Interface
* `logNotice(string message)`
* `logWarning(string message)`
* `logError(string message)`
* `reportBug(string message=null)`
* `reportCrash(string message=null)`

##Notification Levels
The reporter will need to support notifications at the following levels of severity

* **information** key events in the app
* **warning** something unexpected happened
* **error** something broke and we had to stop doing something because of it

##Logging
The reporter must log notifications it receives. This log will be used for debugging purposes when developers are addressing bugs found in the application. Information included in a log record should include the following:

* time stamp
* notification level
* message
* location in the code that created the notification (if possible) e.g. file, line number, method name etc.
* application version
* small stack trace (if possible). Just a few of the most recent callers.

Some of the information above is noted as `if possible` because that information must not be manually supplied when creating the notification (for ease of implementation and to reduce errors). Therefore the possibility of collecting that information dynamically will depend on the platform.

###Size Limit
The log file should be allowed to grow up to some determined size (perhaps `200KB`). Once this size is reached the log should be truncated to fit within the approved size. When truncating the log file you must remove the oldest entries first and always in between log entries e.g. don't cut a log entry in half.

##Reporting to Github
The reporter must be able to submit issues to github using a [personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) to communicate with the [GitHub API](https://developer.github.com/v3/). The reporter should be able to submit two types of issues to GitHub:

* Bug Report (must include a `bug report` tag)
* Crash Report (must include a `crash report` tag)

Each of these issues must be tagged with the current version of the application e.g. `1.0.0`. The issues body must contain the following information:

* application version (human readable)
* build number (the non-human readable version number)
* platform (os) version (human and non-human readable)
* Hardware brand
* stack trace (only for crash reports)
* log history



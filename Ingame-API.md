#dcgui2 ingame integration protocol description
*The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.*

##Outgoing messages
Outgoing messages must be written to logfile 07642. Each message is in a single line. Parameters are separated with ;; (semicolon semicolon).

`(1|0);;(0|1|3|5|6|7|9);;String;;String`

* First parameter is whether the input is raw HTML. This option is only available to users of level L6 and higher and should not be enabled by default. "1" will be parsed as true, everything else as false.
* Second parameter is the level to which the message will be sent. It shall be one of 1, 3, 5, 6, 7 or 9 for public messages and must be 0 for private messages. The user must not have a possibility to send a message to a level higher than his user level.
* The third parameter is the target, if the message is a private message. It must be a valid user name for private messages and may be "null" or any other string for public messages.
* The fourth parameter is the actual message. It shall not contain ;; or line breaks. Line breaks must be escaped as "\n", ;; should be escaped appropriately or dropped (either case must be documented).

##Incoming messages and status information
The client uses textfile id 7641, which should be reloaded regularly to sync with new texts.
Status messages will be stored in page id 7641. tid 0 will store the own user name, 1 the own user level. 2 will hold connection status information:

* 0 = Disconnected. Text input should be disabled, a warning may be displayed.
* 1 = Connected. Everything OK.
* 2 = Silenced. Text input must be disabled. A warning should be displayed.
* 3 = Kicked. A warning must be displayed. The player ship may be destroyed on kick.

tid 3 holds the highest used message tid. The client should not attempt reading if this value is lower than 0.

tid 4 holds the number of users online.

tid 5 holds the time of the last update.

Messages will be stored in page id 7642, starting with tid 0, continuously incremented. The format is near to the [[original protocol|Server-API#message--and-userlist]]:

`a=String;;u=(0|1)(1|3|5|6|7|9)(0|1|3|5|6|7|9);;t=String;;i=int;;m=String`

The parameters are passed according to the devchat protocol description, with the exception of m, which is already completely parsed for ingame usage.
Implementation notes:
* Private messages should be presented in a new window, tab, the message log or be highlighted in a different way. The user may be notified of incoming private messages, but should in this case have a possibility to disable notifications.
* Messages of level >1 shall be separated accordingly, by coloring them, displaying them in different windows/tabs or any other suitable mechanism.
* User names may be colored according to their user level.
* Time and message id are optional. The user should be able to configure whether they are displayed. The message ID may be cropped to the last 3 digits.

The user list will be stored in page id 7643. It contains one user in each tid, preformatted and ready for output. It should be displayed in any way in the main message window.

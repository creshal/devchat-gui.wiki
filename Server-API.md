#Devchat protocol and server interface description
Note: This is mostly a memo to myself to make sure I have this always at hand. But might be interesting...
##Fetch messages
`http://www.egosoft.com/x/questsdk/devchat/obj/request.obj?lid=1` To get incremental updates, replace 1 with the last fetched message ID (lid=0 returns only the current server time).
##Fetch user list
`http://www.egosoft.com/x/questsdk/devchat/obj/request.obj?users=(1|semicolon-separated list of user IDs)` Second options will only return a list by the server if the current user list differs. Recommended to not use timeouts.
##Send a post
`http://www.egosoft.com/x/questsdk/devchat/obj/request.obj?cmd=post&chatlevel=LEVEL&textinput=TEXT` with level one of {1,3,5,6,7} (and probably 9?) and text being an URL-encoded ASCII string with everything non-ASCII as HTML entities (Nope, it's not possible to post to a higher level than you have yourself).
##View the history of a certain date
`http://www.egosoft.com/x/questsdk/devchat/obj/request.obj?date=MM/DD/YYYY`
##Logging out
`http://www.egosoft.com/x/questsdk/devchat/obj/request.obj?cmd=logout_silent` (cmd=logout would send a cheap, ugly logout message aswell, but that's not done by any client).

##Format of returned XML documents

###Message- and userlist
<dl><dt style="font-weight:bold">devchat</dt><dd>No properties itself, only childnodes:<dl><dt style="font-weight:bold">chatproperties</dt><dd>Same:<dl><dt style="font-weight:bold">lastconn</dt><dd>Holds the <code>value</code> attribute containing the current server time in a string of the format <code>%m/%d/%Y %k:%M:%S</code></dd></dl></dd><dt style="font-weight:bold">ces</dt><dd>Contains the chat entries in its child elements:<dl><dt style="font-weight:bold">ce</dt><dd>One entry, with the entry's properties as its attributes:<ul><li><em>a</em>: The author's user name.</li><li><em>u</em>: The mode of the entry coded as 3-digit decimal number. First digit indicates whether the client should show the username (1 for normal messages, 0 for e.g. /me). Second digit is the user level (1,3,5,6,7,9). Third digit is the message level (same as user levels, plus 0 for PMs).</li><li><em>t</em>: Time of the entry (<code>%H:%M</code>).</li><li><em>i</em>: The message ID. Used for incremental requests (see above)... and an indicator whether other users sent each other PMs and/or someone posted on levels above you.</li><li><em>m</em>: The actual message. Normal HTML code, quoted, escaped, as sent by the client (note that greenies enter raw HTML, so expect everything except valid HTML code – pseudocode a la &lt;sarcasm&gt;, Mission Director/Script Editor scripts, ...).</li></ul></dd></dl></dd><dt style="font-weight:bold">cus</dt><dd>Contains the users online in its child elements:<dl><dt style="font-weight:bold">cu</dt><dd>One entry, with the user's properties as its attributes:<ul><li><em>n</em>: The user name.</li><li><em>uid</em>: The user ID.</li><li><em>l</em>: The first digit holds the user level, the second letter indicates the profile language (D – German, E – Everything Else).</li><li><em>s</em>: If not empty, the user is away, the away message will be "AWAY" if none specified, "DND" if /dnd (stroke out in the browser client) and "Away: STEALTH" for Goldies with stealth mode active (and "Away: $message" for everything else).</li></ul></dd></dl></dd></dl></dd></dl>

###History
Same as message list, with the difference that the <code>ce</code>-elements are placed directly under the <code>devchat</code>-tag, without a <code>ces</code>-tag inbetween and no <code>chatproperties</code>-element present.

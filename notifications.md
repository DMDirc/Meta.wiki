# Notifications

'Notifications' settings control where all text output in DMDirc is displayed. When an event is received, DMDirc attempts to find a setting in the 'notifications' domain with the name of the event. If this setting exists, its value can control where and how the corresponding text is displayed. If the setting doesn't exist, events default to the owning window (so channel events go to the channel window, server events to the server window, and so forth).

Some notification settings are exposed in the preferences dialog under Messages → Notifications. Some of these settings allow you to switch between basic options, and some have some more complex notification targets such as the 'Whois' output, which can be configured to automatically show in the window where you last issued a /whois command for the appropriate nickname. You can alter notification settings using the /set command, for example /set notifications away all will make DMDirc show the “You are now away” message in all windows belonging to a server, instead of just the server window itself. The valid notification targets are described below.

## Notification targets

### active

_**Syntax**: active

The event will be displayed in the most recently used window which belongs to the same server.

### all

_**Syntax**: all_

The event will be displayed in all windows which belong to the same server.

### channel

_**Syntax**: channel:channelName [fallback]_

The event will be displayed in the channel named channelName. If there is no such channel on the relevant server, the fallback parameter will be checked and if present, will be used as the target instead. If the fallback parameter doesn't exist in this case, the event is displayed in the parent window and a DMDirc user error is raised.

### comchans

_**Syntax**: comchans:userName [fallback]_

The event will be displayed in any channel which userName is also present in. If there are no such common channels on the relevant server, the fallback parameter will be checked and if present, will be used as the target instead. If the fallback parameter doesn't exist in this case, the event is displayed in the parent window and a DMDirc user error is raised.

### fork

_**Syntax**: fork:notificationTarget1|notificationTarget2|notificationTarget3…_

Allows multiple notification targets to be executed for the same event. Any number of notification targets may be specified, separated by the pipe character (|), but these targets may not contain pipes themselves. If you require pipes in a forked target, you can use the group: target as a work around.

### format

_**Syntax**: format:formatName:notificationTarget_

Changes the format which will be used for the event in question to the one specified by formatName. The actual notification target is then determined by notificationTarget.

### group

_**Syntax**: group:groupName_

Uses the notification target defined in the setting named “notification.groupName”. The target within this group setting may be any notification target except for group or format.

### lastcommand

_**Syntax**: lastcommand:command_

Each window associated with the server is checked to find the last one which executed the command command. If no window executed a matching command, the target is treated as though it were “self”. The following rules apply to command:

It does not include the command or silence characters (e.g., 'foo' will match the user entering /foo and /.foo)
It is treated as a regular expression
It may reference arguments to the event in the same style as formatters - e.g. %1$s, %2$s, etc.

### none

_**Syntax**: none_

The event is not displayed.

### self

_**Syntax**: self_

The event will be displayed in the window that owns it, i.e. the channel window for channel events, server window for server events, etc.

### server

_**Syntax**: server_

The event will be displayed in the server window which owns the window that the event belongs to.

### window

_**Syntax**: window:windowName_

The event will be displayed in a window called windowName, belonging to the server. If the window does not exist, it will be opened when the first event is received.
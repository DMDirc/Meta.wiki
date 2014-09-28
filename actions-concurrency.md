# Actions Concurrency
Because actions are executed in parallel, they may be prone to concurrency problems. An obvious example of this was found in the “channel colours” action pack in releases prior to DMDirc 0.6.3. The pack contained actions which tested the colour of a window, and in certain situations then changed that colour. When two events happened in succession, action 1 tested the colour, action 2 tested the colour, action 1 set the colour, and then action 2 set its own colour; the second set is undesirable as the condition for action 2 may no longer apply. This manifested itself most obviously by highlight colours being overridden by other colours in some circumstances.

The solution to these problems is action concurrency groups. Each action may now specify a single concurrency group; only one action within each concurrency group may be executed at once, in effect making the execution serialised. This is an advanced feature which should only be used sparingly and by users with a firm grasp of concurrency issues, as it has the potential to cripple the performance of DMDirc if used incorrectly.

To specify a concurrency group, a new keysection called **concurrency **needs to be added to the action file, and a key of **group **needs to be specified with the group name. When choosing a group name, it is good practice to select a name unlikely to be used by another actions author unintentionally. A good candidate would be a reversed URL (ala a Java package name), for example com.mywebsite.actions.mygroup.

    keysections:
      metadata
      ...
      concurrency
  
    ...

    concurrency:
      group=com.mywebsite.actions.mygroup
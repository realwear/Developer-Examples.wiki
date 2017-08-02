## Show Help Intent
Applications can populate the Show Help list at runtime using a special Broadcast Intent. 


|  Intent | Description  |
| --- |  --- |
| com.realwear.wearhf.intent.action.UPDATE_HELP_COMMANDS |  Intent name |

|  Intent Extra | Intent Type | Description  |
| --- |  --- |  --- |
| com.realwear.wearhf.intent.extra.HELP_COMMANDS |  String Array |  The list of commands for the help window are provided as a String array, using the identifier |
| -com.realwear.wearhf.intent.extra.SOURCE_PACKAGE |  Extra |  Additionally the name of the current package must be sent using the identifier  |

## Source Code

```java
String ACTION_HELP_TEXT = "com.realwear.wearhf.intent.action.UPDATE_HELP_COMMANDS";

String EXTRA_TEXT = "com.realwear.wearhf.intent.extra.HELP_COMMANDS";
String EXTRA_SOURCE = "com.realwear.wearhf.intent.extra.SOURCE_PACKAGE";


final ArrayList<String> helpCommands = new ArrayList<>();
helpCommands.add("Command One");
helpCommands.add("Command Two");

final Intent intent = new Intent(ACTION_HELP_TEXT);
intent.putStringArrayListExtra(EXTRA_TEXT, helpCommands);
intent.putExtra(EXTRA_SOURCE, getPackageName());
sendBroadcast(intent);
```

Note: Passing these Help commands to Show Help is just for user’s reference. Any combination of text can be passed. The text passed is not used by the speech recogniser.


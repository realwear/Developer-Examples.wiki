Speech Recogniser Intent

The WearHF system automatically handles the speech recognition on HMT-1. It does this by scanning the current screen display, and extracting user controls it deems necessary to speech enable. However, this automatic system can be overridden manually by an application who wants full control over the experience.

Applications take control of the speech recogniser by sending the Override Intent, along with a list of commands to listen for. The intent name is ‘com.realwear.wearhf.intent.action.OVERRIDE_COMMANDS’.
 
The speech commands to listen for are provided as a String of commands, each separated by a ‘|’ character. ‘com.realwear.wearhf.intent.extra.COMMANDS

Additionally the name of the current package must be sent using the identifier ‘com.realwear.wearhf.intent.extra.SOURCE_PACKAGE’.

An optional Boolean (true or false) can be supplied to the intent. This specifies whether the speech recognizer should also listen for the global commands (‘show help, navigate back, navigate home’, etc…) The default value is ‘true’ ‘com.realwear.wearhf.intent.extra.GLOBAL_COMMANDS’

An optional Boolean (true or false) can be supplied to the intent. This specifies whether the ACTION button should be used as a way to exit the application and go to home screen. The default value is ‘true’
‘com.realwear.wearhf.intent.extra.ACTION_BUTTON_HOME’
```java
String ACTION_OVERRIDE = "com.realwear.wearhf.intent.action.OVERRIDE_COMMANDS";

String EXTRA_COMMANDS = "com.realwear.wearhf.intent.extra.COMMANDS";
String EXTRA_SOURCE = "com.realwear.wearhf.intent.extra.SOURCE_PACKAGE";
String EXTRA_GLOBAL = "com.realwear.wearhf.intent.extra.GLOBAL_COMMANDS";
String EXTRA_BUTTON = "com.realwear.wearhf.intent.extra.ACTION_BUTTON_HOME";

Intent intent = new Intent(ACTION_OVERRIDE);
intent.putExtra(EXTRA_COMMANDS, “Start|Stop|Press Me”);
intent.putExtra(EXTRA_SOURCE, getPackageName());
sendBroadcast(intent);
```

WearHF will now listen for the supplied commands. This will continue until 
a)	The command is spoken. A SPEECH_EVENT message will be sent out and the speech recognizer will remain stopped until a new OVERRIDE command or RESTORE command is passed in.
b)	The user presses the ACTION button, which will take the system to the Home Screen whereby normal speech operations will resume
c)	The current application exits and a new application takes its place, whereby normal speech operations will resume.

 
Applications can listen for when the speech recogniser has detected a result. The broadcast listener for this is: ‘com.realwear.wearhf.intent.action.SPEECH_EVENT. 
Multiple data fields are provided in this intent:
com.realwear.wearhf.intent.extra.COMMAND : the command spoken and recognised
com.realwear.wearhf.intent.extra.ORIGINAL_COMMAND : the command sent by the application – will usually be same as COMMAND, but may be stripped of extra spaces or unwated characters.
com.realwear.wearhf.intent.extra.CONFIDENCE: The confidence level reported by the speech recogniser. The higher the confidence, the more closely the spoken words matched the returned phrase (ranges 4000-8000, where higher is better).

```java
String ACTION_SPEECH_EVENT = "com.realwear.wearhf.intent.action.SPEECH_EVENT";
String EXTRA_COMMAND = "com.realwear.wearhf.intent.extra.COMMAND";
String EXTRA_ORIG_COMMAND = "com.realwear.wearhf.intent.extra.ORIGINAL_COMMAND";
String EXTRA_CONFIDENCE = "com.realwear.wearhf.intent.extra.CONFIDENCE";

private BroadcastReceiver speechBroadcastReceiver = new BroadcastReceiver() {
 @Override
 public void onReceive(Context context, Intent intent) {

  if (intent.getAction().equals(ACTION_SPEECH_EVENT)) {
   //Speech detected  
  }
 }
};
```

When an application has finished with the speech recognizer it should send a message to restore normal operations, using the "com.realwear.wearhf.intent.action.RESTORE_COMMANDS" intent.

```java
String ACTION_RESTORE = "com.realwear.wearhf.intent.action.RESTORE_COMMANDS";

Intent intent = new Intent(ACTION_RESTORE);
sendBroadcast(intent);
```


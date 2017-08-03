### Speech Recogniser Intent

By using the Speech Recogniser intent your application can manually override the default WearHF service and you can inject the commands you wish to speak.

|  Intent | Description  |
| --- |  --- |
| com.realwear.wearhf.intent.action.OVERRIDE_COMMANDS |  Applications take control of the speech recogniser by sending the Override Intent, along with a list of commands to listen for |

|  Extra Name | Description  |
| --- |  --- |
| com.realwear.wearhf.intent.extra.COMMANDS |  The speech commands to listen for are provided as a String of commands, each separated by a ‘|’ character. |
| com.realwear.wearhf.intent.extra.SOURCE_PACKAGE |  Name of the current package must be sent using the identifier  |
| com.realwear.wearhf.intent.extra.GLOBAL_COMMANDS |  An optional Boolean (true or false) can be supplied to the intent. This specifies whether the speech recogniser should also listen for the global commands (‘show help, navigate back, navigate home’, etc…) The default value is ‘true’  |
| com.realwear.wearhf.intent.extra.ACTION_BUTTON_HOME |  An optional Boolean (true or false) can be supplied to the intent. This specifies whether the ACTION button should be used as a way to exit the application and go to home screen. The default value is "true" |

## Example
```java
String ACTION_OVERRIDE = "com.realwear.wearhf.intent.action.OVERRIDE_COMMANDS";

String EXTRA_COMMANDS = "com.realwear.wearhf.intent.extra.COMMANDS";
String EXTRA_SOURCE = "com.realwear.wearhf.intent.extra.SOURCE_PACKAGE";
String EXTRA_GLOBAL = "com.realwear.wearhf.intent.extra.GLOBAL_COMMANDS";
String EXTRA_BUTTON = "com.realwear.wearhf.intent.extra.ACTION_BUTTON_HOME";

Intent intent = new Intent(ACTION_OVERRIDE);
intent.putExtra(EXTRA_COMMANDS, "Start|Stop|Press Me");
intent.putExtra(EXTRA_SOURCE, getPackageName());
sendBroadcast(intent);
```

WearHF will now listen for the supplied commands. This will continue until:
<br>  a)	The command is spoken. A SPEECH_EVENT message will be sent out and the speech recogniser will remain stopped until a new OVERRIDE command or RESTORE command is passed in.
<br>  b)	The user presses the ACTION button, which will take the system to the Home Screen whereby normal speech operations will resume
<br>  c)	The current application exits and a new application takes its place, whereby normal speech operations will resume.

## Broadcast Listener
Applications can listen for when the speech recogniser has detected a result. The broadcast listener for this is

|  Intent Filter | Description  |
| --- |  --- |
| com.realwear.wearhf.intent.action.SPEECH_EVENT | Name used for registering broadcast listener |

|  Intent Extra | Intent Type| Description  |
| --- |  --- |  --- |
| com.realwear.wearhf.intent.extra.COMMAND | String Extra |The command spoken and recognised |
| com.realwear.wearhf.intent.extra.ORIGINAL_COMMAND |  String Extra |  The command sent by the application – will usually be same as COMMAND, but may be stripped of extra spaces or unwanted characters |
| com.realwear.wearhf.intent.extra.CONFIDENCE |  Int Extra | The confidence level reported by the speech recogniser. The higher the confidence, the more closely the spoken words matched the returned phrase (ranges 4000-8000, where higher is better). |

## Example

```java
    @Override
    protected void onResume() {
        super.onResume();

        registerReceiver(speechBroadcastReceiver, new IntentFilter(ACTION_SPEECH_EVENT));
    }

    @Override
    protected void onPause() {
        super.onPause();
        
        unregisterReceiver(speechBroadcastReceiver);
}

String ACTION_SPEECH_EVENT = "com.realwear.wearhf.intent.action.SPEECH_EVENT";
String EXTRA_COMMAND = "com.realwear.wearhf.intent.extra.COMMAND";
String EXTRA_ORIG_COMMAND = "com.realwear.wearhf.intent.extra.ORIGINAL_COMMAND";
String EXTRA_CONFIDENCE = "com.realwear.wearhf.intent.extra.CONFIDENCE";

private BroadcastReceiver speechBroadcastReceiver = new BroadcastReceiver() {
 @Override
 public void onReceive(Context context, Intent intent) {

  if (intent.getAction().equals(ACTION_SPEECH_EVENT)) {
                String command = intent.getStringExtra(EXTRA_COMMAND);
                String origCommand = intent.getStringExtra(EXTRA_ORIG_COMMAND);
                int confidence = intent.getIntExtra(EXTRA_CONFIDENCE, -1);
  }
 }
};
```
## Restore Normal Services

When an application has finished with the speech recognizer it should send a message to restore normal operations, using the "com.realwear.wearhf.intent.action.RESTORE_COMMANDS" intent.

|  Intent | Description  |
| --- |  --- |
| com.realwear.wearhf.intent.action.RESTORE_COMMANDS |  Restore's normal operations |

## Example

```java
String ACTION_RESTORE = "com.realwear.wearhf.intent.action.RESTORE_COMMANDS";

Intent intent = new Intent(ACTION_RESTORE);
sendBroadcast(intent);
```


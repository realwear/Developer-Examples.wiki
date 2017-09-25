### Text to Speech Intent

Applications can use the built-in WearHF Text-to-Speech system to speak text aloud. The intent name is ‘com.realwear.wearhf.intent.action.TTS’. 
The text to speak out is passed as a String array, using the identifier ‘com.realwear.wearhf.intent.extra.text_to_speak’
An optional ID number can be supplied to the intent. This ID number will be broadcast out when the speaking has completed. The ID must be greater than 0 for it to be returned. ‘com.realwear.wearhf.intent.extra.tts_id’
An optional Boolean (true or false) can be supplied to the intent. This specifies whether the speech recognizer should be paused while the system is speaking. A value of true will pause the speech recognizer, while a value of false will allow the speech recognizer to listen during speech playback. The default value is ‘false’ ‘com.realwear.wearhf.intent.extra.pause_speech_recognizer’

```java
String ACTION_TTS = "com.realwear.wearhf.intent.action.TTS";
String ACTION_TTS_FINISHED = "com.realwear.wearhf.intent.action.TTS_FINISHED";

String EXTRA_TEXT = "com.realwear.wearhf.intent.extra.text_to_speak";
String EXTRA_ID = "com.realwear.wearhf.intent.extra.tts_id";
String EXTRA_PAUSE = "com.realwear.wearhf.intent.extra.pause_speech_recognizer";

Intent intent = new Intent(ACTION_TTS);
intent.putExtra(EXTRA_TEXT, "Hello World");
intent.putExtra(EXTRA_ID, 34);
sendBroadcast(intent);
```

Applications can listen for when the TTS engine has completed speaking a phrase. The broadcast listener for this is: ‘com.realwear.wearhf.intent.action.tts_finished’. If the tts_id was passed into the original intent, it will be returned with this Intent.

```java
private BroadcastReceiver ttsBroadcastReceiver = new BroadcastReceiver() {
 @Override
 public void onReceive(Context context, Intent intent) {

  //When the TTS is pressed we must release our microphone
  if (intent.getAction().equals(ACTION_TTS_FINISHED)) {
   //TTS completed  
  }
 }
};
```

 

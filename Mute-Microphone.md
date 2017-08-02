## Microphone Release / Regain Intent

The microphone on HMT-1 is under full time control of the built-in speech recogniser.
However, this control can be overridden such that a third-party application can access the microphone itself. Third party applications can request the microphone control using an Intent messaging scheme. The basic flow is as follows:
<br> <br>•	Application Requests Microphone
1.	Application sends Intent to system to request microphone control
2.	System turns off its speech recogniser and releases the microphone
3.	System sends back an Intent message to Application when microphone is released

•	Application uses microphone
1.	During this time HMT is not usable through its standard speech interface – it is effectively ‘dumb’.

•	Application monitors for PTT button press
1.	PTT button indicates the user wants speech control again
2.	Application listens for Intent message from system and cleans up if found

•	Application Finishes and Releases Microphone
1.	Application sends an Intent to the system to indicate it has released the microphone.
2.	System receives Intent, re-opens microphone and resumes speech control.

 
## Intent Flow
Code wise, the Intent flow is as follows:

1.	The Application broadcasts an intent to the main services (called WearHF) to request microphone control. Pass in the name of the application package as Intent data. This is where the system will return the ‘microphone released’ message to.  When the microphone is released a message is displayed on the screen (message to tell user how to regain speech control). The default message can be overridden by passing in the optional ‘mute text’ parameter, or hidden entirely using the optional ‘hide text’ parameter.


```java
String ACTION_RELEASE_MIC = "com.realwear.wearhf.intent.action.RELEASE_MIC";
String ACTION_MIC_RELEASED = "com.realwear.wearhf.intent.action.MIC_RELEASED";

String EXTRA_MUTE_TEXT = "com.realwear.wearhf.intent.extra.MUTE_TEXT";
String EXTRA_HIDE_TEXT = "com.realwear.wearhf.intent.extra.HIDE_TEXT";
String EXTRA_SOURCE_PACKAGE = "com.realwear.wearhf.intent.extra.SOURCE_PACKAGE";


Intent intent = new Intent(ACTION_RELEASE_MIC);
intent.putExtra(EXTRA_SOURCE_PACKAGE, getPackageName());
intent.putExtra(EXTRA_MUTE_TEXT, “I’ve taken control of the mic!”);
sendBroadcast(intent);
```

2.	WearHF closes down its speech recogniser and when ready will broadcast back an Intent to the application to notify it that the microphone has been released

```java
private BroadcastReceiver micBroadcastReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
	//When system has closed down ASR we get the MIC-RELEASED message
	if (intent.getAction().equals(ACTION_MIC_RELEASED)) {
    	    //Do something in our code to use the microphone
	}
    }
}
```

3.	When the application has finished with the microphone it can send an Intent to WearHF services to tell it to resume speech recognition service.

```java
Intent intent = new Intent(ACTION_MIC_RELEASED);
intent.putExtra(EXTRA_SOURCE_PACKAGE, getPackageName());
sendBroadcast(intent);
```

4.	While the microphone is under application control the system monitors the ACTION button on the headset. The user expects that pressing the ACTION button once will stop the current applications’ use of the microphone and revert to standard speech control. The application should listen for a MIC_RELEASE request from the system and respond accordingly.

```java
private BroadcastReceiver micBroadcastReceiver = new BroadcastReceiver() {
 @Override
 public void onReceive(Context context, Intent intent) {

  //When the Action Button is pressed we must release our microphone
  if (intent.getAction().equals(ACTION_RELEASE_MIC)) {
   //Close down our microphone and let the system know Mic is released
   Intent newIntent = new Intent(ACTION_MIC_RELEASED);
   intent.putExtra(EXTRA_SOURCE_PACKAGE, getApplicationContext().getPackageName());
   sendBroadcast(newIntent);
  }
 }
};
```

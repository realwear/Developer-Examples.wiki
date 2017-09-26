### Dictation Intent

An application can make use of RealWear's speech to text engine by using an intent to pop-up the dictation dialog box. The intent will open the dictation dialog box and once the user has accepted the input then the result will be received in the onActivityResult method in their application.

```java
public final static String ACTION_DICTATION = "com.realwear.keyboard.intent.action.DICTATION";    

public void onStartDictation(View view) {
        // send an intent to start dictation
        Intent intent = new Intent(ACTION_DICTATION);
        startActivityForResult(intent, 34);
}

    /////////////////////////////////////////////////////////////////////////////
    //
    // Listen for result from external Activity
    //
    /////////////////////////////////////////////////////////////////////////////
public void onActivityResult(int requestCode, int resultCode, Intent data) {
        Log.d(TAG, "On Activtiy Result");

  if (resultCode == Activity.RESULT_OK && requestCode == 34) {
      String result = "[Error]";
           if (data != null) result = data.getStringExtra("result");
             textField.setText(result);
  }
}
```
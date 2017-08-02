The HMT-1 barcode application can be used by third party applications. These applications can launch the barcode application directly, and ask the user to read a barcode. The resulting captured barcode can be returned to the calling application.

```java
public static final int RequestCode = 2232;

String ACTION_BARCODE = "com.wearnext.intent.action.barcodescann";
String EXTRA_METHOD = "get_barcode";

Intent intent = new Intent(ACTION_BARCODE);
intent.putExtra(EXTRA_METHOD, "");

startActivityForResult(intent, RequestCode);
```

## Activity Result

```java
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        switch (requestCode) {
            case RequestCode:
                if (resultCode == RESULT_OK) {
                    String result = data.getStringExtra("code");
                    ((TextView)findViewById(R.id.barcode)).setText(result);
                }
                break;
        }
}
```

The HMT-1 barcode application can be used by third party applications. These applications can launch the barcode application which will ask the user to scan a barcode. The data from the captured barcode will be returned to the calling application.

## Launch barcode scanner

```java
  private static final int RequestCode = 2232;

  private static final String ACTION_BARCODE =
      "com.wearnext.intent.action.barcodescann";
  private static final String EXTRA_METHOD = "get_barcode";

  ...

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
        }
        break;
      }
  }
```

## Media Player Intent

The HMT-1 document viewer can be used by third party applications. These applications can launch the document viewer application directly, and pass in a PDF document or image to view.  In order to launch a video the user can pass the location of the file they wish to open. This video must be saved locally on the device

Applications simply broadcast Intent.ACTION_VIEW with the file’s URI and Mime type.


```java
Intent intent = new Intent(Intent.ACTION_VIEW); 
intent.addCategory(Intent.CATEGORY_DEFAULT); 

File file = new File(“/sdcard/myfile.h264”)
String mimeType = MimeTypeMap.getSingleton().getMimeTypeFromExtension(
		     MimeTypeMap.getFileExtensionFromUrl(file.toURI().toString())); 

if (mimeType != null) { 
final MediaMetadataRetriever retriever = new MediaMetadataRetriever(); 
retriever.setDataSource(file.getAbsolutePath()); 
mimeType = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_MIMETYPE); 

intent.setDataAndType(Uri.fromFile(file), mimeType); 
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
startActivity(intent)
```

 

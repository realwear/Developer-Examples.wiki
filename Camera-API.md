### Get Image

```java
        private static final int CAMERA_REQUEST = 1889;

        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        startActivityForResult(intent, CAMERA_REQUEST);
```

### Get Image Location

```java
        private static final int CAMERA_REQUEST_URI = 1888;

        photoFile = new File(Environment.getExternalStorageDirectory(), "snapshot.jpg");
        if (!photoFile.exists()) {
            try {
                photoFile.getParentFile().mkdirs();
                photoFile.createNewFile();
            } catch (IOException | SecurityException e) {
                Log.e(TAG, "takePhotoFile", e);
                Toast.makeText(this, "Could not create file " + photoFile.getAbsolutePath(), Toast.LENGTH_LONG).show();
                return;
            }
        }

        Uri fileUri = Uri.fromFile(photoFile);

        Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
        intent.putExtra(MediaStore.EXTRA_OUTPUT, fileUri);
        startActivityForResult(intent, CAMERA_REQUEST_URI);
```
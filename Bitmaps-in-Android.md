In Android devices, where there is usually a crunch for memory,loading large bitmaps can often cause the famous ```OutOfMemoryError```. So below are the steps which can be used for avoiding this memory crash.

## Read Bitmap information 
Before decoding the ```Bitmap``` from any source using functions such as ```decodeByteArray()``` or ```decodeResource()```, we should check the dimensions and the type of bitmap. This way we could avoid decoding bitmaps which will take too much memory or at least we can load a downsampled version of those.

In all of the Bitmap decode functions, there is a parameter ```BitmapFactory.Options```.Using this object, we can find the size and type of that bitmap before decoding it as follows 
```
BitmapFactory.Options options = new BitmapFactory.Options();
options.inJustDecodeBounds = true;
BitmapFactory.decodeResource(getResources(), R.id.myimage, options);
int imageHeight = options.outHeight;
int imageWidth = options.outWidth;
String imageType = options.outMimeType;
```


## Using inSampleSize to load bitmaps
If the image size detected from the above method is 1024*768, then its not worth loading this image in a thumbnail of size 128*96. To tell the decoder to subsample the image, loading a smaller version into memory, set ```inSampleSize``` to true in your ```BitmapFactory.Options``` object. For example, an image with resolution 2048x1536 that is decoded with an ```inSampleSize``` of 4 produces a bitmap of approximately 512x384.

Here’s a method to calculate a sample size value that is a power of two based on a target width and height
```
public static int calculateInSampleSize(
            BitmapFactory.Options options, int reqWidth, int reqHeight) {
    // Raw height and width of image
    final int height = options.outHeight;
    final int width = options.outWidth;
    int inSampleSize = 1;

    if (height > reqHeight || width > reqWidth) {

        final int halfHeight = height / 2;
        final int halfWidth = width / 2;

        // Calculate the largest inSampleSize value that is a power of 2 and keeps both
        // height and width larger than the requested height and width.
        while ((halfHeight / inSampleSize) > reqHeight
                && (halfWidth / inSampleSize) > reqWidth) {
            inSampleSize *= 2;
        }
    }

    return inSampleSize;
}
```

To use this method, first decode with ```inJustDecodeBounds``` set to true, pass the options through and then decode again using the new ```inSampleSize``` value and ```inJustDecodeBounds``` set to false:
```
public static Bitmap decodeSampledBitmapFromResource(Resources res, int resId,
        int reqWidth, int reqHeight) {

    // First decode with inJustDecodeBounds=true to check dimensions
    final BitmapFactory.Options options = new BitmapFactory.Options();
    options.inJustDecodeBounds = true;
    BitmapFactory.decodeResource(res, resId, options);

    // Calculate inSampleSize
    options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight);

    // Decode bitmap with inSampleSize set
    options.inJustDecodeBounds = false;
    return BitmapFactory.decodeResource(res, resId, options);
}
```
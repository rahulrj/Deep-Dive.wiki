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
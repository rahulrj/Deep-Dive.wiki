Helper for the common pattern of implementing a ```BroadcastReceiver``` that receives a device wakeup event and then passes the work off to a ```Service```, while ensuring that the device does not go back to sleep during the transition. It acquires a device lock event and prevents the CPU from sleeping or dimming the screen according to the flags provided.  It provides two methods
startWakefulService(Context context, Intent intent)
completeWakefulIntent(Intent intent)

## startWakefulService
It uses a ```SparseArray``` to maintain a list of active locks in the system. The ```id``` used here in a simple auto-incremented integer. So if 2,147,483,647 components use ```WakeFulBroadcastReceiver``` at the same time, it will cause Integer Overflow !!!.

```SparseArrays``` map integers to Objects. Unlike a normal array of Objects, there can be gaps in the indices. 
It is intended to be more memory efficient than using a ```HashMap``` to map Integers to Objects.
This container keeps its mappings in an array data structure, using a binary search to find keys. 
 To help with performance, the container includes an optimization when removing keys: instead of compacting its array immediately, it leaves the removed entry marked as deleted. The entry can then be re-used for the same key, or compacted later in a single garbage collection step of all removed entries. This garbage collection will need to be performed at any time the array needs to be grown or the the map size or entry values are retrieved.
 Another important aspect of ```SparseArray``` is that it only uses an array to store all elements while ```HashMap ```uses ```Entry```, so``` SparseArray``` costs significant less memory than a ```HashMap```
 It is intended to be more memory efficient than using a ```HashMap``` to map Integers to Objects, both because it avoids auto-boxing keys and its data structure doesn't rely on an extra entry object for each mapping.

Coming back to WBR, the intent that is passed to it is given a separate id which is stored in the ```SparseArray``` so that it can be removed when the task is done. A wakelock is acquired using the ```PowerManager``` class function ```powerManager.newWakeLock```. 
It just acquires a ```PARTIAL_WAKE_LOCK``` which is 
> Ensures that the CPU is running; the screen and keyboard backlight will be allowed to go off.If the user presses the power button, then the screen will be turned off but the CPU will be kept on until all partial wake locks have been released
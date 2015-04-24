
This class is actually an ```ExecutorService```that you can subclass to create custom thread pools and it can be customized a lot. It will execute the given task using one of the internally pooled threads.
The syntax of its commonly used constructor is 
```
public static final Executor THREAD_POOL_EXECUTOR
            = new ThreadPoolExecutor(CORE_POOL_SIZE, MAXIMUM_POOL_SIZE, KEEP_ALIVE,
                    TimeUnit.SECONDS, sPoolWorkQueue, sThreadFactory);
```
```corePoolSize``` – Minimum number of threads to keep in the pool. Initially there are zero threads in the pool, but as tasks are added to the queue, new threads are created. If there are idle threads but the thread count is lower than the CORE_POOL_SIZE, then new threads will keep on being created.

```maximumPoolSize``` – Maximum number of threads to allow in the pool. If this is more than the corePoolSize and the current number of threads is >= corePoolSize, then new worker threads will be created only if the queue is full.

```sPoolWorkQueue``` – The task queue which’ll only hold Runnable tasks. It's a ```BlockingQueue.```  

```sThreadFactory``` - It creates new threads on demand. More useful instead of hardwiring the calls to new Thread().

The following are the requirements for Queuing and Dequeuing a task from the ```BlockingQueue.```
* If fewer than corePoolSize threads are running, the Executor always prefers adding a new thread rather than queuing.
* If corePoolSize or more threads are running, the Executor always prefers queuing a request rather than adding a new thread.
* If a request cannot be queued, a new thread is created unless this would exceed maximumPoolSize, in which case, the task will be rejected.

**I didnt write about this on detail because it was written for the sole purpose of assisting my post on ```AsyncTask```. I will elaborate on this shortly.**


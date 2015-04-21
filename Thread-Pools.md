The Android Framework provides different types of ```Executors```, each one with a different execution policy tailored for different use cases. The most common type of 'Executor' is ```ThreadPoolExecutor```. A ```ThreadPoolExecutor``` manages a pool of threads thats going to execute the tasks and also a work queue.

## Thread Pools
* A thread pool is a group of pre-instantiated threads that are ready for work. They are more suitable for executing large number of small tasks. This prevents the need of creating a thread large number of times. 
* It is used when you want to limit the number of threads that run in an application at the same times. Instead of creating a new thread again and again, just give the task to the ThreadPool and they will assign a thread for it.
* For executing concurrent tasks, just put them in a queue and assign the queue to TP.As soon as the TP has any empty thread, it will take one of the tasks.
* Internally the tasks are inserted into a Blocking Queue which the threads in the pool are dequeuing from. When a new task is inserted into the queue one of the idle threads will dequeue it successfully and execute it. The rest of the idle threads in the pool will be blocked waiting to dequeue tasks.

A thread pool can be implemented by
* First create threads and hold them in idle state.
*  A container to store these threads. Queue can work.
*  When the pool is handed a Task, it takes a thread from the container (or waits for one to become available if the container is empty), hands it a Task, and meets the barrier. This causes the idle thread to resume execution, invoking the execute() method of the Task it was given. Once execution is complete, the thread hands itself back to the pool to be put into the container for re-use and then meets its barrier, putting itself to sleep until the cycle repeats.

Here is a simple ```ThreadPool``` implementation according to the description above
```
class PooledThread extends Thread{
    
    private boolean isStopped=false;
    private BlockingQueue taksQueue=null;

    public PooledThread(BlockingQueue queue){

       this.taskQueue=queue;
    }
  
    public void run(){
      
       while(!isStopped){

           Runnable task=(Runnable)taskQueue.dequeue();
           task.run();
          
       }
    }
}


class ThreadPool{

  List<PooledThread>mThreadPool=new ArrayList<PooledThread>();
  BlockingQueue mBlockingQueue=null;

  public ThreadPool(int noOfThreads,int noOfTasks){

      mBlockingQueue=new BlockingQueue(noOfTasks);
      
      for(int i=0; i<noOfThreads; i++){
            mThreadPool.add(new PoolThread(mBlockingQueue));
        }
        for(PoolThread thread : mThreadPool){
            thread.start();
        }
  }

  public void execute(Runnable task){

      mBlockingQueue.enqueue(task);
  }

}
```

```Executors``` framework provides methods to create thread pool using the following functions.

* ```newFixedThreadPool```: this method returns a thread pool whose maximum size is fixed. It will create new threads as needed up to the maximum configured size. When the number of threads hits the maximum, the thread pool will maintain the size constant.
* ```newCachedThreadPool```: this method returns an unbounded thread pool, that is a thread pool without a maximum size. However, this kind of thread pool will tear down unused thread when the load reduces.
* ```newSingleThreadedExecutor```: this method returns an executor that guarantees that tasks will be executed in a single thread.
* ```newScheduledThreadPool```: this method returns a fixed size thread pool that supports delayed and timed task execution.
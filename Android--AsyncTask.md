# Android-AsyncTask
This post deals with the internal implementation of AsyncTask. I was just curious to find out what happens and now i found out, i decided to publish it so that it can help others.

## My Implementation
SO the best i could think of AsyncTask is that it does the following when i call ```doInBackground(params).```
```
Thread thread = new Thread() {
    @Override
    public void run() {
       
    }
};
thread.start();
```
I had no idea how the different ```Threads``` are handled in this case or how do i return the result from ```get()``` method? So i dived-deep and here are the results.

## AsyncTask Overview
The important components that constitute an AsyncTask is
### Callable
This component is almost like ```Runnable``` in the sense that both are designed for classes whose instances are to be executed on other thread.  But the difference is that it can also return a result and it can throw checked exceptions while a ```Runnable``` can't do these. While implementing it yourself, you would have to override its ```call()``` method to execute the task and make it return a value.  

In AsyncTask, we wrap our main task in a ```Callable``` and pass that to a ```FutureTask.``` The ```Callable``` that is used here is ```WorkerRunnable<Params,Result>mWorker```. ```Result``` is passed as parameter to the ```Callable``` because it returns a value of type ```Result``` from its ```call()``` method.
```
 class WorkerRunnable<Params, Result> implements Callable<Result> {
        Params[] mParams;
    }
```

### FutureTask
* It is a component that helps in writing asynchonous code. 
* A given task can be wrapped in a FutureTask and the it can be run asynchronously on an ```Executor``` and the FutureTask promises to return some result in the future.
* It provides methods to start and cancel a computation, query to check if the computation is complete and also return the value of computation.
## What is a Handler?
A ```Handler```allows you to send ```Runnable``` objects ```and Message``` objects associated with a thread’s ```MessageQueue```. Each ```Handler``` instance is associated with a single thread and that thread's message queue. When you create a new ```Handler```, it is bound to the thread / message queue of the thread that is creating it -- from that point on, it will deliver messages and runnables to that message queue and execute them as they come out of the message queue.

## How to pass data using Handlers?
When you have to pass any messages to a thread or get a message from other thread, the receiving thread needs a ```MessageQueue```. By default, the thread created using ```new Thread()``` does not have a ```MessageQueue``` associated with it. So to associate a ```MessageQueue```to the thread, we need  a ```Looper```. 
```	 
Class MyThread extends Thread{
	 
     @Override
     public void run(){
		
         Looper.prepare();
	 Looper.loop();
      }	 
   }
```	 
Here ```prepare()``` prepares the ```MessgaeQueue``` and ```loop()``` starts running the ```MessageQueue```(It will start looking at the MessageQueue and processing the messages.)

## Who sends the messages to MessageQueue and how are the messages processed?
This is done by the ```Handler```. A handler is associated with the thread that creates it. Handler provides methods to receive messages as well as send and schedule it. Here is a `Handler``` created to recieve the message.
```
   class MyThread extends Thread{
		
       public Handler mHandler;
		
	@Override
	public void run{
		
	   Looper.prepare();
           mHandler=new Handler(){		  
              public void handleMessage(Message msg){
				
	           //Handle this message
	      }
           };
		  Looper.loop();
         }	 
      }
```
Now, any other class having a reference to mHandler will be able to call the send or post methods of the Handler class to send a message to our thread.
So,to pass data to the UI thread, we will have to create a ```Handler``` in the UI thread. Here we dont need any ```Looper``` because the UI thread be default already  has a ```Looper```. For a thread created using ```new Thread{}```, we need a ```Looper```.
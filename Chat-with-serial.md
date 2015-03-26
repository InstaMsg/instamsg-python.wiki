###  Description
This is a reference guide for chatting with any device connected on serial port using [InstaMsg Chat](/github.com/InstaMsg/instamsg-js/tree/master/examples/Instamsg-Chat).

### Get client id & client secret for your client

Follow [quick Start](http://instamsg.io/docs/quick-start)  to create your account and register your client.


### Download script

After registering your client on InstaMsg, just download [instamsg.py](https://github.com/InstaMsg/instamsg-python/blob/master/src/instamsg.py) & [chat-with-serial.py](https://github.com/InstaMsg/instamsg-python/blob/master/examples/chat-with-serial.py)  and change the following setting in chat-with-serial.py from line number 7 to 11 :

**ComPort**  = port number in which your device is connected <br />
**BaudRate** = BaudRate of your device <br />
**Parity**   = Parity of your device <br />
**ClientId** = Your InstaMsg client id <br />
**AuthKey**  = Your InstaMsg auth key

now run chat-with-serial.py script using your command prompt.  

### Setup InstaMsg Chat app
Follow [these](https://github.com/InstaMsg/instamsg-js/wiki/InstaMsg-Chat) instructions to setup InstaMsg Chat app.

### Start Chat

Now you all set to chat with your device. :+1: 

Start sending messages or commands to your device using  InstaMsg Chat and you will get a reply from your device.




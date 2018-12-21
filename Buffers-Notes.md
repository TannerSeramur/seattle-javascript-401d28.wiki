# Buffers and Streams
### What is a buffer? 
Buffers act almost like storage containers that store values in hexavalue form. The reason we do this is to minamalize the amount of storage we use and once we get in to this base hex value form we can build a stream which will transfer that data from one location to another. 
### How to go from string to buffer?
#### ‘let buf = Buffer.from(STINGHERE)’
We can use this command to conver a string to a buffer. 
#### How can we go from hex value to string?
This is easy. All you have to do is add ‘.toString()’ and the end of the buffer varible and that will read and convert your file into string format. 
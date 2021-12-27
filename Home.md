**A comparison between java and python**
***
In this page we will see in depth the differences between running 1000, 10000, and 100000 Nodes graphs in java and python.
Python programs are generally expected to run slower than Java programs, but they also take much less time to develop. Java is generally faster and more efficient than Python because it is a compiled language. 

The PC used to run all the algorithms on big graphs runs on macOS Monterey 12.1 on an Apple M1 chip with 8 GB of memory.

_Java Runtime:_

| 1000 Nodes | 10000 Nodes  | 100000 Nodes |
| --------------- | --------------- | --------------- |
| shortest_path - 281 ms| shortest_path - 805 ms| shortest_path -  9 sec 619 ms|
| center - 2 sec| center - 3 min 23 sec| center - timeout|
| tsp - 837 ms| tsp - 46 sec 730 ms| tsp - timeout|
| load - 313 ms| load - 750 ms| load - 9 sec 386 ms|
| save - 414 ms| save - 1 sec 160 ms| save - 15 sec 793 ms|



_Python Runtime:_

| 1000 Nodes | 10000 Nodes  | 100000 Nodes |
| --------------- | --------------- | --------------- |
| shortest_path - 83 ms| shortest_path - 5 sec 410 ms| shortest_path -  timeout|
| center - 1 min 5 sec| center - timeout| center - timeout|
| tsp - 789 ms| tsp - 1 min 4 sec| tsp - timeout|
| load - 12 ms| load - 155 ms| load - 3 sec 977 ms|
| save - 93 ms| save - 831 ms | save - 14 sec 564 ms|


As we can see, in most cases python is much slower than java.

Java and Python graphs:

![Java Graph](https://media.discordapp.net/attachments/771708714625138691/924935522927935498/unknown.png) 

![Python Graph](https://cdn.discordapp.com/attachments/771708714625138691/924937028318134272/unknown.png)





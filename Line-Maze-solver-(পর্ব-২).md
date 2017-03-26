# পর্ব ২ 
এ পর্বে লিখবো **line Maze Solver** নিয়ে। লাইন ফলোয়ার রোবট এর জন্যে Maze দু'ধরণের হতে পারে 
1. **looped maze solver** 
2. **Non lopped maze solver**

![looped maze](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/looped%20maze.png)
**Looped maze**
![Non looped maze](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/Non%20looped%20maze.png)<br>
**Non looped maze**
<br>
<br>
এই পর্বে মূলত "Non looped line maze solver"  নিয়েই কথা বলব... 
<br>
এ ধরণের Maze solve করতে হলে bot কে দুইবার রান দিতে হয়।
1. প্রথমে bot পুরো পথ একবার ঘুরে অপরপ্রান্তে যাবে, যাকে আমরা বলব   **Mapping** 
2. দ্বিতীয় বার bot টি "shortest_path_follow"  করে আবার আগের জায়গায় ফিরে আসবে। ( কোন "death end" এ ঢুকতে পারবে না )
![death end](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/death%20end.png)
(লাল দাগ গুল "death end")
## Mapping
Mapping সম্পন্ন করতে ৩ টা টেকনিক ব্যবহার হয় 
1. **left hand rule**
2. **right hand rule**
3. **foreword rule**


![](https://media.giphy.com/media/l396FvhXOqm20Pogo/giphy.gif)


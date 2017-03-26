# পর্ব ২ 
এ পর্বে লিখবো **line Maze Solver** নিয়ে। লাইন ফলোয়ার রোবট এর জন্যে Maze দু'ধরণের হতে পারে 
1. **looped maze solver** 
2. **Non lopped maze solver**

![Looped Maze](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/looped%20maze.jpg)
**Looped maze**
![Non looped maze](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/non%20looped%20maze.jpg)<br>
**Non looped maze**
এই পর্বে মূলত "Non looped line maze solver"  নিয়েই কথা বলব... <br>
এ ধরণের Maze solve করতে হলে bot কে দুইবার রান দিতে হয়।
1. প্রথমে bot কে পুরো পথ একবার ঘুরে অপরপ্রান্তে যাবে, যাকে আমরা বলব **mapping** 
2. দ্বিতীয় বার bot টি "shortest_path_follow"  করে আবার আগের জায়গায় ফিরে আসবে। ( কোন "death end" এ ঢুকতে পারবে না )
![death end](https://github.com/seym45/lineFollowingRobot/blob/master/raw%20picture/death%20end.png)
(কোন ধরণের "death end" <i> <b>লাল দাগ </b></i> না ঢুকে <i><b> নীল দাগ </b><i>চিহ্নিত লাইন ফলো করে **end point** এ যেতে হবে )




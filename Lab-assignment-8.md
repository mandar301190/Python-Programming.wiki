# Task

**Name generator using Markov Chain**

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%208/Documents/Screenshot%20(38).png)
* This code shows result of generating states for random choice of letters such as A, B, C. We have defined an array to mention to generate states and each letter with their own random frequency. Three different array with 3 possible combinations.
* The main goal to generate state which occurs the most among others. So, to do that, we are using **Markov(object)** as class which will generate random state,though preceded states as well as not on any sequence of numbers which could have been mentioned already in input. Example for same could be weather system, Search nearby restaurants depending on rating by consumers, etc.
* Here two different states position has been used which defines `current state` and `State now` which will shows which state position is for now. The current state depends on New state value which means most occurred state among others. I believe in this case state A is common and most generated state among others, hence generated as output. 
 
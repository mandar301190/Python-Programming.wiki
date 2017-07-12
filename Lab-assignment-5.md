# Task-1

**Write a python program to create Airline Reservation Booking management systems.**

_Screenshots:-_

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Airline%20booking%20reservation%20system/Documentation/Screenshot%20(351).png)
* This code shows implementation of **Airline Reservation Booking Management System** by using class functionality. Here i am using different classes for information such as passenger, booking id, name, seat information, seat availability. One super class is used to encapsulate all data member and function and sub classes in it. Then at the end one data member function as `main` to pass all arguments. 
* The instances of each individual information about user will be created in `class passenger`.

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Airline%20booking%20reservation%20system/Documentation/Screenshot%20(352).png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Airline%20booking%20reservation%20system/Documentation/Screenshot%20(353).png)
* Above two screenshots for building code where you can see different classes has been assigned for each individual information about user.

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Airline%20booking%20reservation%20system/Documentation/Screenshot%20(354).png)
* Above screenshot shows the final result of Airline reservation system of single passenger. As you can see, all information about passenger has been displayed including seat availability for both economy and first class.
# Task-2

**Encapsulate the functions created in tutorial 3 in one class as Game**

_Screenshots:-_

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Tic%20tac%20toe/Documentation/Screenshot%20(368).png)
* Above code shows implementation of **Tic Tac Toe game** by using class and constructor. As you can see one single class has been created as Game and all relevant functions in code has been encapsulated in it. 
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Tic%20tac%20toe/Documentation/Screenshot%20(369).png)
* Above screenshots shows rest of code for displaying congratulatory message as well as draw message upon player's game.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Tic%20tac%20toe/Documentation/Screenshot%20(370).png)
* This shows winning message as congratulations and asks player whether to play again or not. If player wants to play again the press key **Y**, Otherwise **N**.

**Task-3**

**Using Numpy implement game of life for random matrix of size 10*10. Your python source code should show calculations for birth , survive and death **

_Screenshots:-_

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(355).png)
* This code shows real time implementation of **Game Of Life**. This game works on basis of three factors such as death, survival and birth. Canvas will show cells of equal size which will be randomly generated on board. 
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(356).png)
* Part of code
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(357).png)
* As you can see, turtle function is called which is used to draw pattern, name initials etc. in python. So here cell structure will be drawn by turtle function. 
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(358).png)
* In blue highlighted message shows messages for different purposes such as filling board by cells in random fashion. Similarly other functions such as erase board, quit the board, generates pattern in continuous way, generate pattern in one step at a time etc. 

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(359).png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(360).png)
* This is a resulted cell structure of Game of Life. Blue colored are randomly filled cells on game board. 
* Game works in following way:-
  - Any live cell with fewer than two live neighbours dies, as if caused by underpopulation.
  - Any live cell with two or three live neighbours lives on to the next generation.
  - Any live cell with more than three live neighbours dies, as if by overpopulation.
  - Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(361).png)
* One window of shortcut messages has been create to play the game. User can access different functions mentioned in it.

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(362).png)
* Above representation for continuous pattern generation. Once player presses key C, then pattern will start displaying randomly on board in continuous way by 25 milliseconds of delay.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(363).png)
* Once cells will be dead one by one then at the end this pattern that i have observed. Cell structure as in plus sign way will keep on toggling because of surrounding cell structure. As per rules fewer than two and more than three cells will get died, same situation happening in above case. Rest all cells are dead and cells on board are either live or survival.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(364).png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(365).png)

![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(366).png)
* Above all result shows one step at a time implementation, when player presses key S to generate upcoming pattern.
![](https://github.com/mandar301190/Python-Programming/blob/master/Lab%20assignment%205/Game%20of%20Life/Documentation/Screenshot%20(367).png)
* Result shows implementation of key Q. When player presses key Q then whole board will get cleared or deleted. If user wants to start game again then just have to press key R to randomly fill the pattern.
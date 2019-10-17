# Foundations of Programming
[Course Information](https://fenix.tecnico.ulisboa.pt/disciplinas/FP45179577/2019-2020/1-semestre)

***

### CC Number Generator

The goal of the project is to write a Python program that performs two types of operations: (1) verifies the correctness of a credit card number and (2) generates correct numbers for credit cards. For this:

1. You should write a program that receives a credit card number, determines if it is a correct number, and if so, indicates the issuing network and category of the issuer.
Your program must be invoked via the check_cc function which takes as an argument an integer corresponding to a possible credit card number and returns a tuple containing the card category and network if the number corresponds to a credit card or 'invalid card' string otherwise.

2. You should write a program that takes as its argument a string corresponding to the abbreviation of a “banking and financial services” issuer and which generates a valid credit card number issued by that entity.
The account number created by the issuing entity shall be randomly generated using the function function random (), located in the random library, which generates random numbers in the range [0; 1[. If for a given issuing network there are multiple IIN numbers or different values for credit card number size, your program should choose one at random. Your program must be invoked using the generate_num_cc function of a string argument corresponding to the abbreviation of a sending network.

[**Statement**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/CC%20Number%20Generator/Statement.pdf) (In Portuguese)

[**Implementation**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/CC%20Number%20Generator/cc_number_generator.py)

***

### 2048 Game

2048 is a mathematical puzzle in which a player slides numbered panels on a 4x4 square grid. The game was created in March 2014 by Gabriele Cirulli, an Italian web developer, and is available for free on the web and as an app for the various mobile platforms. The goal of the game is to combine panels with the same number until you create a panel with the number 2048. To do this, the player can “drag” the panels in each of four directions — up (N), down (S), left (W) and right (E). When an action is applied to the board, it affects all panes with room to pan. After each move, a new panel appears in a free position of the board, chosen at random. This new panel has, with a probability of 0.8, the number 2 and, with a probability of 0.2, the number 4.

The goal of the project is to write a Python program that allows a user to play the 2048 game on the computer. To do so, you should define a set of data types that should be used to manipulate the information required throughout the game, as well as a set of additional functions that will allow you to play the game itself.

[**Statement**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/2048/Statement.pdf) (In Portuguese)

[**Implementation**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/2048/2048.py)
# Foundations of Programming
[Course Information](https://fenix.tecnico.ulisboa.pt/disciplinas/FP45179577/2019-2020/1-semestre)

***

## Projects

#### CC Number Generator

&nbsp;&nbsp;&nbsp;&nbsp; The intent of this project is to write a Python program that performs two types of operations: (1) verifies the correctness of a credit card number and (2) generates correct numbers for credit cards. 

&nbsp;&nbsp;&nbsp;&nbsp; For this:

1. You should write a program that receives a credit card number, determines if it is a correct number, and if so, indicates the issuing network and category of the issuer.
Your program must be invoked via the check_cc function which takes as an argument an integer corresponding to a possible credit card number and returns a tuple containing the card category and network if the number corresponds to a credit card or 'invalid card' string otherwise.

2. You should write a program that takes as its argument a string corresponding to the abbreviation of a “banking and financial services” issuer and which generates a valid credit card number issued by that entity.
The account number created by the issuing entity shall be randomly generated using the function function random (), located in the random library, which generates random numbers in the range [0; 1[. If for a given issuing network there are multiple IIN numbers or different values for credit card number size, your program should choose one at random. Your program must be invoked using the generate_num_cc function of a string argument corresponding to the abbreviation of a sending network.

[**Statement**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/CC%20Number%20Generator/Statement.pdf) (In Portuguese)

[**Implementation**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/1st%20Semester/Foundations%20of%20Programming/CC%20Number%20Generator/cc_number_generator.py)
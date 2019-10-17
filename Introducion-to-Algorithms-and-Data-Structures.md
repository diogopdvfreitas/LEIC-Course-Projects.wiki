# Introducion to Algorithms and Data Structures
[Course Information](https://fenix.tecnico.ulisboa.pt/disciplinas/IAED7645111326/2018-2019/2-semestre)

***

### Banks Management

The recent financial crisis has demonstrated the need to understand how financial systems are interconnected. One way to do this is to map the financial system in a network, where each node (or vertex) represents a bank and a (oriented) link between two nodes represents a loan. This type of representation makes it possible to analyze the robustness of a financial interaction network in the face, for example, of a collapse of one of its actors. In this project we intend to develop a C program that records and manipulates information regarding the emergence and disappearance of bank links, providing a basis for the development of more complex analysis tools.

Each bank's registry must include the registration number, the bank's name, and its current classification. A bank's rating may represent its current rating, and may in this context take two values: 1 (“good”) or 0 (“bad”). Over time the number of good banks under study may vary, by registration of new institutions, as well as by declassification and promotion of others, assuming that the maximum registration limit is 103 banks.
Whenever a loan is made, a link is added between the two banks involved. You can ask the program for listings of registered banks, among other information.

[**Statement**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/2nd%20Semester/Introducion%20to%20Algorithms%20and%20Data%20Structures/Banks%20Management/Statement.pdf) (In Portuguese)

[**Implementation**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/2nd%20Semester/Introducion%20to%20Algorithms%20and%20Data%20Structures/Banks%20Management/banks_management.c)

***

### Client Check Management

Check issuance, check processing, and account reconciliation is one of the oldest processes in our financial system. In this project we intend to develop a C program that records the issuance of checks, processes them, and reconciles stakeholder accounts after this processing.

Our program will consist of two key entities.
The client entity is characterized by an identifier (or reference). The check entity is composed of the identifier (or reference), value, and two customer identifiers corresponding to the issuer and payee of the check. The attributes of a check are fixed when it is issued.
A check when it is issued is placed in a pool of unprocessed checks. All checks have distinct identifiers. When given the processing order, it will be removed from the processing pool. Checks are usually processed in order of issue, but may be sporadically processed in another order.
You can ask the program for listings of outstanding checks, as well as information about the values associated with each customer in the check pool.


[**Statement**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/blob/master/1st%20Year/2nd%20Semester/Introducion%20to%20Algorithms%20and%20Data%20Structures/Client%20Check%20Management/Statement.pdf) (In Portuguese)

[**Implementation**](https://github.com/diogopdvfreitas/LEIC-Course-Projects/tree/master/1st%20Year/2nd%20Semester/Introducion%20to%20Algorithms%20and%20Data%20Structures/Client%20Check%20Management)
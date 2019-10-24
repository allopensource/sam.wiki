# Introduction
Sam is an implementation of transaction management for REST based microservices using Saga pattern. 
This is an orchestration based implementation where Sam is responsible for executing the transactions and maintain the intermediate states. Sam is written in Java and built on top of Spring Framework.

The name "Sam" represents short form of Saga Manager and is also inspired by the character "Samwise, the Brave" in J. R. R. Tolkien's epic "The Lord of the Rings".
From https://en.wikipedia.org/wiki/Samwise_Gamgee
The hobbit Samwise is the chief supporting character of The Lord of the Rings, in which he fills an archetypal role as the sidekick of the primary protagonist, Frodo Baggins. 

# About Saga
Introduced in 1987 for breaking and managing Long Lived Transactions into smaller transactions in a centralized database. This sequence of Transaction is called a SAGA.
Each smaller transaction Ti has a Compensating transaction Ci. For example a insert will have a delete as compensating transaction.
A coordination system is in place to identify failures and start the compensating transactions.
Can be applied to microservices, where a Ti and Ci are REST endpoints.

For more information about Saga refer : 
https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf
https://microservices.io/patterns/data/saga.html 
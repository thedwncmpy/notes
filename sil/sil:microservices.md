[TOC]

---

# intro

we are introduced to microservices through the story of a food 

delivery company. like many others they have outgrown their 

current monolithic application. 

### pros vs cons (monolith)

(p) initial rapid development

(p) changes that affect two separate systems can be changed with 

   minimal coordination since all code lives in a single place

(c) ilities suffer - maintainability, updatability, testability.

(c) barrier to understand codebase increases as developers need 

   to understand greater parts of the codebase just to make 

   changes or get going if they are being onboarded. 

(c) fault isolation

(c) ability to try new frameworks and libraries

(c) hardware optimization

### cube principle

in development when it comes to scaling up there are three ways 

to do so. the first along the x axis is to just spin up more 

instances of you application. the z axis represents partitioning 

the data. while the y represents breaking up a monolithic 

services for microservices.

### what is a microservice?

defined in many ways a microservices are pieces of software 

loosely coupled to form an application. in the case of the food

delivery business, process orders, payments, and  handle 

restaurant and customer data. they are tied together via APIs.



### pattern and pattern languages

patterns are a collection of “best practices” for a variety of 

coding frameworks and paradigms. and multiple patterns working 

together to create an application is called a pattern language.

like i mentioned earlier, there are some patterns that dell with 

direct code development some that tackle infrastructure, and 

lastly how to have services communicate with each other.

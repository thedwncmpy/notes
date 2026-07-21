[TOC]

---

# Diffie Hellman



> **With Diffie–Hellman key exchange, two parties arrive at a common secret key, without passing the common secret key across the public channel.**



### Introduction

In the modern era we take modern excryption for granted, nowadays

every layer is so far abstracted away; we aren’t really aware of how 

are data is getting to api endpoints, webhooks, databases, etc in a 

secure manner. To give a real world example, when you give the USPS a 

letter you assume it will get to its destination securely without 

being tampered with. Well over the internet (unsecure) one of the 

important security layer is ensure encrypted communication between you 

and whichever device you are connecting to. 



### High Level Concept (Secure the channel)

We are going to achieve security by encrypting the data that can only be

decoded by a particular key both parties poses, we are first going to 

agree on a public value that we don’t care if anyone intercepts and we are 

going to apply our private keys to the value and we are going to handshake 

(swapping their current keys) then we are going to apply our private keys so

we will have essentially have a combined keys that is the combination 

of the same keys.



### DLP

This concept is the backbone of modern cryptography, the point is that it is 

difficult to solve essentially a mathematical one-way function. The oppisite

of what would be solving an exponential like 2^x = 8 (x=3). Simple logorithm.



 

**The Easy Part:** Given g, x, and p, finding y is fast (even with massive numbers) 

using a method called modular exponentiation.



**The Hard Part:** Given g, y, and p, finding x is computationally "intractable" 

for large numbers. There is no known efficient algorithm to do this on a classical

computer once the numbers get big enough (e.g., 2048-bit primes).



### Authentication 

Image you want to make sure that when something is sent it can be read 

only by that person. what they do is multiply two really big prime numbers 

and make that public so when you encode when that number he is the only one

that can decode (RSA encryption).

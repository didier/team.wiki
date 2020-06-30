# Hashing passwords
For back-end A1 and my branch in the team project of Project Tech I made a login feature. A good social platform site that works account based should work with hashed passwords to make it save and not easy to hack in order to guarantee the privacy of the users, so for my topic I choose hashing passwords.

## What is password hashing?

Hashing is turning text into non-readable strings. For example you put in "Hello" as a password and the algorithm makes it something un-understandable, e.g. "yy2i3rjif9f7g78jd", a totally random generated string. 

"Hashing performs a one-way transformation on a password, turning the password into another String, called the hashed password. “One-way” means that it is practically impossible to go the other way - to turn the hashed password back into the original password" (https://docs.oracle.com). 

### Difference between hashing and encrypting
The big difference in between encrypting and hashing is that hashing is not reversible. This means that you can't recall the password after it has been hashed. This is super save. 

## Properties

Password hashing requires the following properties: 

* Have a unique salt per password (salt may only be used once across the database containing all password hashes) to prevent a bruteforce attack of compromising the data in one run.
* Fast on software (executing the function once must be relatively fast)
* Slow on hardware (executing the function concurrently should be slow, this to prevent brute forcing on distributed systems)(Kauffman, L, 2013).

A salt is a non-secret, unique value in the database which is appended (depending on the used algorithm) to the password before it gets hashed. Note that the only requirement of a salt should be that it is unique in the database, which means that random generation does not need to be cryptographically random. A salt is used to prevent Rainbow Table lookups (an attack where you calculate a table of hashes for passwords)(Kauffman, L, 2013). You don't have to create the salt yourself, the library does it for you.

A pepper is a secret value (a key) which is used to turn the hash into a HMAC (The pepper does not necessarily mean HMAC. The pepper is best described as a secret key which turns the hash function into a MAC. There are good and bad ways to do a MAC; one good way is HMAC.). A HMAC is like a hashing function, but cannot be reproduced without knowing the key. This could increase security if an attacker would only have access to the database and not to the place where the key is actually stored. The problem is that often in data compromises an attacker will at least have access to the hard disk and in some cases even the memory. If the attacker can obtain the key, then the pepper does not add any security to the hashing algorithm.

There are a few popular tools that you can implement in your project to hash passwords for you. The most common and standard one is bcrypt. 

## bcrypt
bcrypt is currently the defacto secure standard for password hashing. It’s derived from the Blowfish block cipher which, to generate the hash, uses look up tables which are initiated in memory. This means a certain amount of memory space needs to be used before a hash can be generated. This can be done on CPU, but when using the power of GPU it will become a lot more cumbersome due to memory restrictions. Bcrypt has been around for 14 years, based on a cipher which has been around for over 20 years. It’s been well vetted and tested and hence considered the standard for password hashing. (Kauffman, L, 2013). 

Bcrypt is popular because it's slower than other password hashing tools. Hashing passwords slower is saver, because it's not possible for a computer to guess all the possibilities the hashing happens on a slower tempo.


## How to implement bcrypt in your Node.js project

You install bcrypt using npm by just typing `npm install bcrypt` in your projects terminal. 

Then, on the entry-point file on your server, in our project login.js, you create a set of variables to refer throughout the implementation:

const bcrypt = require('bcrypt')

This is the way we have inplemented bcrypt in our project:

![bcrypt example](https://github.com/sybrenmolenaar/bloktech/blob/master/images/bcrypt.png?raw=true)


### sources:
Oracle. (n.d.). Password Hashing. Password Hashing, Oracle Docs. Retrieved June 20, 2020, from https://docs.oracle.com/cd/E26180_01/Platform.94/ATGPersProgGuide/html/s0506passwordhashing01.html#:~:text=Hashing%20performs%20a%20one%2Dway,back%20into%20the%20original%20password.

Kauffman, L. (2013, September 5). About Secure Password Hashing « Stack Exchange Security Blog. Retrieved June 20, from 2020 Security.Blogoverflow.Com. https://security.blogoverflow.com/2013/09/about-secure-password-hashing/#:%7E:text=Passwords%20should%20be%20hashed%20with,providing%20most%20security%20is%20bcrypt.

Arias, D. (2018, May 31). Hashing in Action: Understanding bcrypt. Auth0. Retrieved June 20, 2020, from https://auth0.com/blog/hashing-in-action-understanding-bcrypt/

Seytonic. (2016, December 16). Password Hashing, Salts, Peppers | Explained! YouTube. Retrieved on June 22, 2020 from https://www.youtube.com/watch?v=--tnZMuoK3E

Chris Courses. (2017, May 24). Hashing Passwords | Node Authentication Tutorial – Part 3. YouTube. Retrieved on June 22, 2020 from  https://www.youtube.com/watch?v=lMSM-95XH2E&t=36s
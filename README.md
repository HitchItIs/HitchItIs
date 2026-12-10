# Can Luca Oelker

I am currently retraining as an application developer in Germany. Outside my coursework, I like building small programs that solve practical problems. I am especially interested in Python and IT security. Most of what you see here comes from learning by building, testing, and fixing things myself.

## What I enjoy working on

Python programs, command line tools, APIs, automation, and the basics of IT security. I also enjoy making software that is useful to other people, not just code that looks good in a repository.

## Projects

### [AP1 Trainer](https://github.com/HitchItIs/shiny-palm-tree)

A desktop app I built to practise for the first part of the FIAE final exam. It covers subnetting, data transfer, RAID, number systems, pricing calculations, and service level agreements. It creates questions, checks answers, runs short exam simulations, and saves progress locally. The project includes a separate test suite.

### [Password Leak Checker](https://github.com/HitchItIs/pwned_password-check)

A Python tool that checks passwords against the Have I Been Pwned Pwned Passwords service. It calculates the SHA1 hash locally, sends only the first five characters to the range API, then checks the remaining part on the local machine. It also has a batch mode with asynchronous processing and request limits.

### [File Encryptor](https://github.com/HitchItIs/File_Encryptor_MVP)

A Python program for encrypting and decrypting local files with Fernet from the cryptography package. I wrote about 99% of this project myself. It creates a key when needed, turns the original file into an encrypted file that looks like random data, and removes the original after encryption. The encrypted file can only be turned back into the original using the matching key. I liked this project because it worked in practice and gave me a clear result from the code I wrote.

The key is stored locally in a file called `secret.key`. Keep it safe. If it is lost, the encrypted file cannot be recovered. The program uses normal file deletion, not secure erasure, so keep backups.

## Tools and technologies

Python, Git, Windows, Linux, Bash, asyncio, requests, aiofiles, unittest

## Find me elsewhere

[LinkedIn](https://www.linkedin.com/in/can-luca-oelker-047a143b1/)

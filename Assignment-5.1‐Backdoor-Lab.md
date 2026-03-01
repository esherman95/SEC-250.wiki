# Overview

For this lab, the goal is to create logs from exploiting a manufactured backdoor, acting as both the attacker and victim

# Assignment Requirements

## Start

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%231.png" alt="General1" />

First, setting up logging for the system.

## Victim Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%232.png" alt="Victim1" />

To start, the victim opens up a connection allowing for the attacker to send a message

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%233.png" alt="Victim2" />

Next, they close the old connection and open a new one that allows for terminal commands

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%234.png" alt="Victim3" />

With access to commands, a password is put in a file on the remote machine.

## Attacker Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%235.png" alt="Attacker1" />

The attacker is able to connect to the remote machine and send a message

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-5.1%236.png" alt="Attacker2" />

With command execution, the attacker is able to check the network settings and hostname of the machine. They are also able to put the password in the file.

## Logs

I was unable to get logs during class because I mistyped the configuration the first time.

## Questions

### Question 1

The host, or listener is the one that executes the shell process. That is why the text file can be found on that machine.

## Question 2

The first one is unable to execute commands. According to the man page for nc, -e designates using a file, which is why the file for the shell comes after it. It makes the attacker have much larger capabilities because executing shell commands is a lot more dangerous than sending messages.

## Question 3

If an attacker can execute commands, then they can create persistence. There are a lot of ways to do that, for example creating a user and using ssh. The file is stored wherever the host executed the command.

## Question 4

As mentioned before, persistence can be gained by creating a use with privileges. The best way to do this depends on the level of logging the host is doing. The attacker could brute-force the password of an administrator and give their own account privileges. They could also set up a task to automatically copy data from a server to their own machine with a system daemon. Lastly, they could make changes so that the system doesn't take the logs it should so they go unnoticed.

## Question 5

I can't do this right now

## Question 6

It would not have captured 443 traffic because it was not meant for that. To capture that, the rules could add in options to look over every or just more ports.
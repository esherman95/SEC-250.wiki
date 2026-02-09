# Questions

## Question 1

Their servers are running apache version 2.4.49

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-2.1%231.png" alt="Image1" />

## Question 2

CVE-2021-41773 allows for path traversal and is associated with this version of Apache. Path traversal is the concept of moving through the directories on a server with access to a service that server is serving.

## Question 3

Mtire attack \# T1190 is the code for the technique “Exploit Public-Facing Application.”

## Question 4

The open ports on the machine were 22, 21, and 80\. Port 22 is used for secure shell (ssh), a remote session protocol.

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-2.1%232.png" alt="Image2" />

## Question 5

The leadership team login usernames are publicly available on their website. Alex Rodriguez, the security analyst, would probably have significant privileges.

## Question 6

The decoded password was Think-Collect-Practical-Best-Gift. It was in Caesar Cipher with a shift of nine.

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-2.1%233.png" alt="Imag3" />

## Question 7

There was a risk acceptance form in the web root.

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-2.1%234.png" alt="Image4" />

## Question 8

* Looked for a vulnerability in the system.  
* Used nmap to find the open ports on the server  
* Went back to the website to find privileged users  
* Used an online decoder to see what encryption method was used on the password  
* Tried logging into each of the accounts listed on the website  
* Got into Alex Rodriguez’

## Question 9

I would probably be able to detect it at the point the nmap scan happened or shortly after because there aren’t a lot of people that should be hitting port 22 on that machine and it wouldn’t be difficult to just ask all of the people that have that access.

## Question 10

I believe that on a scale from 1-10, the Apache 2.4.49 vulnerability is an eight. The CVSS score was 7.4. The business only looked at how much money it would lose them from that contract, but if the vulnerability was exploited and the attacker got into a different VLAN, they could easily cost the company a lot more than that.

## Question 11

It was purely because of money. They had a multi-million dollar deal with a company and if they updated it, they would have lost that

## Question 12

I disagree with what they did not only because they put their profits above their system's safety, but also because that vulnerability being exploited could cost them a lot more than a few million dollars. When a company gets attacked, it often costs in excess of 10 million dollars.

## Question 13

To reduce the risk of being attacked, they put the server in a special subnet that is not exposed to the wider internet.

## Question 14

I don’t necessarily think that the controls are adequate, but the only thing that would make it more safe is updating the system.

## Question 15

I think if the client fully understands and accepts the risk, it is ethical to run a system with a vulnerability.

## Question 16

The point it becomes negligent is the point at which the customer does not understand the risk and is unable to make a well informed decision on if they should use the product.

## Question 17

The leadership team should face legal consequences if the damage is clearly a product of their design or large case of negligence. They are a cybersecurity firm, which means that the risk is higher and I would argue that they deserve to be held accountable to a higher degree than other companies that have other responsibilities.

# Takeaways

## Commands

* `nmap \[Options\] \[IP/Hostname\]` for scanning ports on a machine  
* `cat \[File\]` for reading the contents of a file  
* `cd \[directory\]` for changing directories.

## General

* Companies often put profits over security  
* When working with a company as a cyber-security professional, someone may have to push to get systems more secure. 
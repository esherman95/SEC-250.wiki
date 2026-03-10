# Overview

This lab requires that different 

# Sections

## Challenges

### Challenge 1

#### Part 1

##### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%231.png" alt="Screenshot" width="400">

The hint for this challenge is a link that leads to an invalid page
  
<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%232.png" alt="Screenshot" width="400">

This proves that the system will execute scripts because it is just saying it is an invalid script instead of giving the whole request.  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%233.png" alt="Screenshot" width="400">  

Here is a working script that opens a pop-up window

##### Reflection

This is A04:2025 \- Injection, It is code not approved by the website being run on that site.  

The vulnerability could lead to someone using code to take advantage of the server or user. An example would be if someone had control of a public wifi network and set the DNS to automatically go to that page and then redirect to the normal site.  

A fix is to only let actual files be accessed on the site, not arbitrary code on the URL.

#### Part 2

##### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%234.png" alt="Screenshot" width="400"> 

This is the account made for the assignment  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%235.png" alt="Screenshot" width="400">  

I chose to use the snippet that makes a popup when moused over

##### Reflection

This is also A04:2025 \- Injection. I created the snippet, which means that there was something injected into the site.  

This vulnerability’s impact could be that someone unknowingly runs code on their machine when doing something as simple as putting their mouse over text.  

To fix it, I would make sure that users can’t make code run on the server when it hasn’t been created or vetted by someone that could notice malicious code.

#### Part 3

##### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%236.png" alt="Screenshot" width="400">  

The next step is to go to my profile  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%237.png" alt="Screenshot" width="400">  

I then change the profile color preference to “red' onload='alert(1)' onmouseover='alert(2)” because there is a vulnerability that makes it possible to have code executed through the settings of the site.  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%238.png" alt="Screenshot" width="400">

Whenever I go on to my profile and hover over the color, I see this.

##### Reflection

This is injection. The color is not supposed to have code in it and it is being "injected" into the server, then client.

This vulnerability could have a fairly profound impact. If somebody did that to an unsuspecting person and it was doing something other than making a pop-up, then it could execute a lot of different things on the client's device.

To fix it, I would prevent the code from executing by blocking html tags as valid answers in the text box.

### Challenge 2

#### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%239.png" alt="Screenshot" width="400">  

I created a new account to be a victim  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2310.png" alt="Screenshot" width="400">  

Then, I made a snippet as that victim  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2311.png" alt="Screenshot" width="400">  

I copied and sent the link to delete the snippet to myself.  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2312.png" alt="Screenshot" width="400">  

It turns out that there was no cool stuff after all and my snippet was deleted.

#### Reflection

I don't think that this applies to any of the OWASP Top 10.

This has a fair amount of impact if it actually happens. Most of the time if something is important, it will be backed up anyway.

To fix this, I would make sure there is some sort of verification for deleting user content. If that is in place, there is no way to delete something without the user's knowledge unless the attacker has access to the server, which is a significantly bigger issue.

### Challenge 3

#### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2314.png" alt="Screenshot" width="400"> 

I went to [https://google-gruyere.appspot.com/666332837382682456358830498359768396874%2f..%2fsecret.txt](https://google-gruyere.appspot.com/666332837382682456358830498359768396874%2f..%2fsecret.txt)  to find a message. I used %2f instead of / in the url because I use a chromium-based browser and most of them have protections against path traversal

#### Reflection

This is Security Misconfiguration. There should be something stopping a user to go up in directories.

The impact risk for this one is very high. There is a chance if your server is on a UNIX-like file system (it probably is), then it is very easy to access things like user accounts, passwords, and installed apps.

### Challenge 4

#### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2313.png" alt="Screenshot" width="400">  

I uploaded a file and saw that the path was based on my user  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2315.png" alt="Screenshot" width="400"> 

I created a user named ..  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2315.png" alt="Screenshot" width="400">  

I uploaded a file as that user  

I’m not sure why, but it didn’t show up on my browser when I go to the URL from the last challenge

#### Reflection

This is Security Misconfiguration. Just as last time, there should be something preventing path traversal

There is a large amount of impact this could cause. An attacker could change basically any file they want to on the server that is in one of the parent directories.

There is a way to fix it by blacklisting usernames that include ".." and don't include slashes.  

### Challenge 5

#### Process

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2316.png" alt="Screenshot" width="400"> 

I went to [https://google-gruyere.appspot.com/666332837382682456358830498359768396874/quitserver](https://google-gruyere.appspot.com/666332837382682456358830498359768396874/quitserver) and made the server shut down  

<img src="https://github.com/esherman95/SEC-250/blob/main/Assignment%20Images/Assignment-4.1%2317.png" alt="Screenshot" width="400"> 

When I went back to the server’s page, it looked like this.

#### Reflection

This is security misconfiguration. There should be access controls in place to stop users from managing the server.

This could have huge impact because turning off a server can take down a service, which is not something that anyone wants.

To fix it, only allow certain accounts to access that page.
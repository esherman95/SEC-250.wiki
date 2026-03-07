# Overview

The objective of this assignment is to show understanding the creation and application of asymmetric keys and provide a summary of details about a recent security attack.

# Parts

## Part 1

### Deliverable 1

In the first image, it is describing the basics of symmetric encryption. The public keys (the one with the internet icon) are shared with multiple people, but the private key (the one with the person's face) is kept with the owner. There is a box in the back that can not be unlocked by the public key, only the private.

The second image is a person sending a confidential piece of information. They use the public key to encrypt it. It then goes through multiple hands, where it eventually gets to the recipient and they can use their private key to decrypt it. 

In the last image, it is two scenarios. The first is a person encrypting with their private key. they then send it and the recipients are able to decrypt and know who sent it. The second scenario is another person who is trying to send information, but they are unable to because the recipient knows that it is not the person who is supposed to be sending it.

## Part 2

### Deliverable 1

There was an exploit on Claude from Deepseek, Moonshot AI, and MiniMax.

### Deliverable 2

The vulnerability was a company selling API keys to companies in China, which aren't allowed to access Claude. The keys are registered to the company that sold them, not the ones accessing the models

### Deliverable 3

There were millions of exchanges with Claude, which would cost Anthropic money for power to run and cool the servers. More importantly though, they took a ton of data for training their models.

### Deliverable 4

The best way to prevent this would probably be to keep logs of huge amounts of exchanges and block connections from china instead of just not giving them API keys.

### Deliverable 5

None of them were really impacted. No confidential data was extracted, it was all publicly accessible to people who have access to Claude. There was no loss of integrity because they didn't alter the data on the servers. Technically, availability could have been worse for customers because they were using the resources and may have made other people's go slower. This really shows the diversity of attacks. This had basically nothing to do with the CIA triad, but still could have cost Anthropic a lot of money because of server use and also the indirect cost of customers leaving to go to other AIs, like Deepseek.
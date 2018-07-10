Welcome to the respeaker_receptionist wiki!

INTERNAL USE ONLY: UNPUBLISHED (DRAFT) 
Demo: Door Receptionist System (Written by Jiang Hong and Jake (N CHANAJARUNVIT))

Version 0.1 (July 6, 2018)
⁃	Twilio guide is on the way. (Alpha version now)
⁃	Please comment!


Overview
This tutorial will help with setting up a door receptionist system which is based on ReSpeaker Core v.2 (http://wiki.seeedstudio.com/ReSpeaker_Core_v2.0/). 
Difficulty: Intermediate

Things and skills used in this project

Technical skills
⁃	Python: Basic programming skills
⁃	Bash: Basic commands
⁃	Know basic interactions with ReSpeaker Core v.2 (http://wiki.seeedstudio.com/ReSpeaker_Core_v2.0)

Hardware components

⁃	ReSpeaker Core v.2
⁃	A speaker with 3.5mm jack (or headphones)

Software apps and online services

⁃	Azure account (Bing speech API) - This could be Google Voice Assistant, Baidu, Amazon Alexa or etc.
⁃	Tencent cloud service account (Link: Tencent_Beta) - This is for sending and receiving SMS in mainland China. Twilio works as well but not as stable as Tencent.
⁃	Twilio account (Link: Twilio_Beta doc) - For overseas makers.


*Before you start.
1.	Make sure you have already obtained Bing Speech API key and Tencent Cloud API key (Tutorial here: XXX).
2.	Download codes here. (Zip file: XXX) 

Start
1.	Download the file from here (Link:XXX).
2.	Extract them onto ReSpeaker Core v.2 (‘home’ is a default for this code. You need to change the path if your home directory is not ‘home’.) t
P.S. If you are still not familiar with ReSpeaker Core v.2, please visit http://wiki.seeedstudio.com/ReSpeaker_Core_v2.0. You can try out-of-box demos on the wiki first.

Add API keys to the code (Download here: XXX)

Location of Bing Speech API key: 
 
Location of Tencent cloud service API key: 
 

At this point, you should be able to interact with ReSpeaker
1.	Plug in the speaker 
2.	Press a button on the back of ReSpeaker Core v.2
3.	You should be able to hear the welcome message and be able to interact with the device. Say “I want to see Bill” to ReSpeaker and the device will ask your name. (Because a default database has “Bill” so the device can recognize the name.)


Additional tips:

Adding more names to the system
1.	Access these two files on extracted: “username_en.txt” and “allname.txt”

 
 
2.	Add names to the list by using the same format as seen on text files.

Changing the message content
1.	Search for the message part in the code and change.
2.	Make sure your new message structure is exactly the same as in Tencent Cloud, otherwise it will fail.


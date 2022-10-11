# Hello everyone this is a write-up for Corridor room in try hack me.
### First thing to do is running nmap for port scanning, nothing is found but port 80[HTTP].

![nmap_sacn](https://user-images.githubusercontent.com/91025219/195116014-fe7b3bf1-f1e5-41cf-b736-9556aaf3c38f.jpg)

### I ran directory search tools like gobuster but I found nothing.
### Going to the web page, there will be a corridor with a lot of doors.

![corridor](https://user-images.githubusercontent.com/91025219/195121968-5e0cb553-e259-41b9-98ac-bf41ad72b3f0.jpg)

### I noticed that every room has a weird string in the URL(looks like a hash).

![URL](https://user-images.githubusercontent.com/91025219/195121658-7e149701-e681-4b9b-bc5d-36ffc257ff21.jpg)

### Going to any online hash analyzer and identifying it.

![hash_idenefy](https://user-images.githubusercontent.com/91025219/195122169-6e90ba68-54a9-41f0-bef2-207864d03266.jpg)

### Cracking the hash with john the ripper(the website in the picture above also cracks MD5 hashes).

![1](https://user-images.githubusercontent.com/91025219/195121029-3167484c-0038-406e-8876-9ee2bcd025f4.jpg)

### if you continue cracking you will find that these hashed are sequences from 1 to 13.

### Since IDOR is mentioned in the room description numbers like -1, 0, and 1 are relatable, so I generated an MD5 hash for 0 and pasted it into the URL.

![zero_hash](https://user-images.githubusercontent.com/91025219/195121476-64bc8603-e55c-48e7-ba69-54bb40eab603.jpg)

![flag](https://user-images.githubusercontent.com/91025219/195121579-24c189db-7c5f-4f89-8419-2df3d5a09cd0.jpg)

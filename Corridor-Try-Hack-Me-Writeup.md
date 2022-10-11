# Hello everyone this is a write-up for Corridor room in try hack me.
https://tryhackme.com/room/corridor
### First thing to do is running nmap for port scanning, nothing is found but port 80[HTTP].

![nmap_sacn](https://user-images.githubusercontent.com/91025219/195116014-fe7b3bf1-f1e5-41cf-b736-9556aaf3c38f.jpg)

### I ran directory search tools like gobuster but I found nothing.
### Going to the web page, there will be a corridor with a lot of doors.

![corridor](https://user-images.githubusercontent.com/91025219/195121968-5e0cb553-e259-41b9-98ac-bf41ad72b3f0.jpg)

### I noticed that every room has a weird string in the URL(looks like a hash).

![URL](https://user-images.githubusercontent.com/91025219/195121658-7e149701-e681-4b9b-bc5d-36ffc257ff21.jpg)

### Going to any online hash analyzer and identifying it.

![hashedit1](https://user-images.githubusercontent.com/91025219/195127249-eefcb83a-1a0e-4b3b-ba0f-24986b8d918b.jpg)


### Cracking the hash with john the ripper(the website in the picture above also cracks MD5 hashes).

![john_edited](https://user-images.githubusercontent.com/91025219/195127336-24568716-8666-4952-b659-13a5ef9e8b46.jpg)


### if you continue cracking you will find that these hashed are sequences from 1 to 13.

### Since IDOR is mentioned in the room description numbers like -1, 0, and 1 are relatable, so I generated an MD5 hash for 0 and pasted it into the URL.

![zedit](https://user-images.githubusercontent.com/91025219/195127629-b58a4766-be1a-4b83-bf99-452fe4747824.jpg)
![edit_flag](https://user-images.githubusercontent.com/91025219/195127826-7d635610-8495-46e3-b022-5aa66c8241bd.jpg)


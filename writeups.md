

#Level 0

 I connected to the Bandit server using the ssh command on port 2220. I used the username bandit0 and the password bandit0 given on the website. Then the login worked .

**
ssh bandit0@bandit.labs.overthewire.org -p 2220   
**

#Level 0 to 1

 I used the ls command to see the files in the home directory and found a file named readme and opened it with the cat command. The file has the password for the next level.
 The password for the next level is text6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR.
 
**
ls            
cat readme   
**

##Level 1 to 2

 the file name was just a dash (-). When I tried cat with only the dash, the terminal kept waiting for input. So I used ./ before the name to tell Linux it was a file in the current folder, and the password appeared.
 The password for the next level is PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
**
ls
cat ./-      
**

**Level 2 to 3**

Here the file name had spaces in it, so a normal cat command did not work. I put the file name inside double quotes so that Linux read it as one name. The file opened and showed the password.
The password for the next level is ```text 7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME ```

```bash
ls
cat "spaces in this filename"   
```

**Level 3 to 4**

The password was in a hidden file inside the inhere folder. I went into the folder with cd and used ls -a to show the hidden files, which start with a dot. Then I opened the hidden file with cat and got the password.
The password for the next level is xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq
```bash
cd inhere
ls -a          
cat .hidden   
```

**Level 4 to 5**

The inhere folder had many files with names starting with a dash. I used the file command to check the type of each file. Only one file had human-readable text, so I opened it with cat and got the password.
The password for the next level is 6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG
```bash
cd inhere
file ./*       
cat ./-file07 
```

**Level 5 to 6**

In this level, I had to find one file inside many folders with a given size and some other conditions. I used the find command with the size 1033 bytes and the not-executable option. It showed only one file, and I opened it with cat to get the password.
The password for the next level is pXa26xhMWaC2SvDotA4r9EgZkulOeSBW
```bash
cd inhere
find . -type f -size 1033c ! -executable   
cat ./maybehere07/.file2                   
```

**Level 6 to 7**

The password file was somewhere on the whole server. It had the owner bandit7, the group bandit6 and a size of 33 bytes. I used find from the root folder with these conditions and added 2>/dev/null to hide the error messages. I opened the file it showed and got the password.
The password for the next level is Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null   
cat /var/lib/dpkg/info/bandit7.password
```

**Level 7 to 8**

The password was in the file data.txt next to the word millionth. The file was very big, so reading it by eye was not possible. I used the grep command to search for the word, and it printed the line with the password.
The password for the next level is VR1ljMayciFxbnUokuQmJFw6QC9VKtub
```bash
grep millionth data.txt   
```

**Level 8 to 9**

The password was the only line in data.txt that appeared one time, and all other lines were repeated. I used the sort command first, because uniq only works on lines that are next to each other. Then I used uniq -u to show the single line, which was the password.
The password for the next level is EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl
```bash
sort data.txt | uniq -u   
```

**Level 9 to 10**

The file data.txt had mostly unreadable data. I used the strings command to take out only the readable text and used grep to find the lines with several equal signs. The password was written after those signs.
The password for the next level is B0s2khmbT9u0geKuOoVGW3JZKhndE3BG
```bash
strings data.txt | grep "=="   
```

**Level 10 to 11**

The data in data.txt was encoded in base64. I used the base64 command with the -d option to decode it. The decoded text showed the password.
The password for the next level is YfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro
```bash
base64 -d data.txt   
```

**Level 11 to 12**

In this level, all the letters in data.txt were rotated by 13 places (ROT13). I used the tr command to move the letters back to normal. After that, the text became readable and showed the password.
The password for the next level is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'   
```

**Level 12 to 13**

The file data.txt was a hexdump of a file that was compressed many times. I made a temporary folder, copied the file there and changed it back to a normal file with xxd -r. Then I kept checking the type with the file command and opened it with gzip, bzip2 or tar until I got the password.
The password for the next level is
```bash
mktemp -d                   
cp data.txt /tmp/mydir
xxd -r data.txt > data     
file data                 
mv data data.gz && gzip -d data.gz
bzip2 -d data.bz2
tar -xf data.tar           
```

**Level 13 to 14**

This level gave a private SSH key file named sshkey.private instead of a password. I used this key with the ssh command to log into bandit14 from the same machine. After login, I read the password from the /etc/bandit_pass folder.
The password for the next level is
```bash
ssh -i sshkey.private bandit14@localhost -p 2220   
cat /etc/bandit_pass/bandit14
```

**Level 14 to 15**

In this level, I had to send the current password to port 30000 on localhost. I used the nc (netcat) command to connect to that port. After I typed the password, the server replied with the password of the next level.
The password for the next level is
```bash
nc localhost 30000   
```

**Level 15 to 16**

This time the password had to be sent to port 30001, but using SSL. I used the openssl s_client command to make a secure connection to that port. After I sent the current password, the server gave me the next password.
The password for the next level is
```bash
openssl s_client -connect localhost:30001   
```

**Level 16 to 17**

I had to find which port between 31000 and 32000 was open and used SSL. I scanned the ports with nmap and then tried the open ones with openssl s_client. Only one port gave back a private key instead of repeating my message. I saved this key in a file, gave it safe permission and used it to log into the next level.
The password for the next level is
```bash
nmap -p 31000-32000 localhost                
openssl s_client -connect localhost:31790    
chmod 600 mykey.private                      
ssh -i mykey.private bandit17@localhost -p 2220
```

**Level 17 to 18**

There were two files, passwords.old and passwords.new, and the password was the only line that was changed. I used the diff command to compare both files. The line shown from the new file was the password.
The password for the next level is
```bash
diff passwords.old passwords.new   
```

**Level 18 to 19**

When I logged in, I was thrown out at once because the .bashrc file logs the user out. So I gave the command in the ssh line itself, before the login finished. This way the readme file was shown and I got the password.
The password for the next level is
```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme  
```

**Level 19 to 20**

In this level, there was a special program named bandit20-do that runs commands as the user bandit20. I used it to read the password file of bandit20. The command printed the password on the screen.
The password for the next level is
```bash
./bandit20-do cat /etc/bandit_pass/bandit20  
```

**Level 20 to 21**

There was a program named suconnect that connects to a port and checks if the given password is correct. First I started a listener with nc on a port and put the current password into it in the background. Then I ran suconnect on the same port, and it sent back the next password.
The password for the next level is
```bash
echo "current_password" | nc -l -p 1234 &   
./suconnect 1234                            
```

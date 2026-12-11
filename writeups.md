

```Level 0```

 I connected to the Bandit server using the ssh command on port 2220. I used the username bandit0 and the password bandit0 given on the website. Then the login worked .
 
```***bashssh bandit0@bandit.labs.overthewire.org -p 2220***```

```Level 0 to 1```

 I used the ls command to see the files in the home directory and found a file  readme and opened it with the cat command. The file has the password for the next level.
 The password for the next level is **6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR**.
 

```***ls***```           
```***cat readme***``` 


```Level 1 to 2```

 the file name was just a dash . When I tried cat with only the dash, it does not worked. So I used ./ before the name to indicate that  it was a file , and the password appeared.
 The password for the next level is **PK8fYLZg2hnHSz83plBL1iEPKdD3QToB**

```***ls***```
```***cat ./-***```

```Level 2 to 3```

file name had spaces , so normal cat command did not work. I put the file name inside double quotes so that it is read as one name. Then the password appeared.
The password for the next level is text **7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME** 


```***ls***```
```***cat "spaces in this filename"***```

```Level 3 to 4```

I went into the folder with cd and used ls -la to show the hidden files and for long listing, which start with a dot. Then I opened the file with cat and got the password.
The password for the next level is **xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq**

```***cd inhere***```
```***ls -a***```          
```***cat .hidden***```

```Level 4 to 5```

 I used the file command to check the type of file. Only one file had human-readable text, so I opened it with cat and got the password.
The password for the next level is **6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG**

```***cd inhere***```
```***file ./****```
```***cat ./-file07***```

```Level 5 to 6```

I used the find command with the size 1033 bytes and the not-executable option. It showed only one file, and I opened it with cat to get the password.
The password for the next level is **pXa26xhMWaC2SvDotA4r9EgZkulOeSBW**

```***cd inhere***```
```***find . -type f -size 1033c ! -executable***```
```***cat ./maybehere07/.file2***```

```Level 6 to 7```

 It had the owner bandit7, the group bandit6 and a size of 33 bytes. I used find from the root folder with these conditions and added 2>/dev/null to hide the error messages. I opened the file it showed and got the password.
The password for the next level is **Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3**


```***find / -user bandit7 -group bandit6 -size 33c 2>/dev/null***``` 
```***cat /var/lib/dpkg/info/bandit7.password***```

```Level 7 to 8```

The password was in the file data.txt next to the word millionth. I used the grep command to search for the word, and it printed the line with the password.
The password for the next level is **VR1ljMayciFxbnUokuQmJFw6QC9VKtub**


```***grep millionth data.txt***``` 


```Level 8 to 9```

 I used the sort command first, because uniq only works on lines that are next to each other. Then I used uniq -u to show the single line, which was the password.
The password for the next level is **EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl**

```***sort data.txt | uniq -u***```

```Level 9 to 10```

 I used the strings command to take out only the readable text and used grep command  to find the lines with several equal signs .The password was written after the signs.
The password for the next level is **B0s2khmbT9u0geKuOoVGW3JZKhndE3BG**

```***strings data.txt | grep "=="***```

```Level 10 to 11```

The data in data.txt was encoded in base64. I used the base64 command with the -d option to decode it. The decoded text showed the password.
The password for the next level is **YfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro**

```***base64 -d data.txt***```   


```Level 11 to 12```

In this level, all the letters in data.txt were rotated by 13 places . I used the tr command to move the letters back to normal. After that, the text became readable and showed the password.
The password for the next level is **GROozWPO8QyN0mGrjUkID0WCYkZiQxrN**

```***cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'***```

```Level 12 to 13```

I made a temporary folder, copied the file there and changed it back to a normal file with xxd -r. Then I kept checking the type with the file command and opened it with gzip, bzip2 or tar until I got the password.
The password for the next level is **qQYQiHOBPR8zR61qxYqX45quvihF2uzk**

```***mktemp -d***
***mkdir first*** **(in tmp)**
***cp data.txt /tmp/first/mydir***
***xxd -r data.txt > mydir***     
***file mydir***                 
***mv mydir mydir.gz*** 
***gzip -d mydir.gz***
***mv mydir mydir.bz2***
***bzip2 -d mydir.bz2***
***mv mydir mydir.tar***
***tar -xf mydir.tar***
***cat data8.bin***```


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

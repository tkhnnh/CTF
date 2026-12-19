Link : [SQ6: The Matryoshka](https://tryhackme.com/room/sq6-the-matryoshka-h34s)

# Enumeration
### nmap scan
```
PORT     STATE SERVICE      REASON         VERSION
21/tcp   open  ssh          syn-ack ttl 61 OpenSSH 5.3 (protocol 2.0)
22/tcp   open  ftp          syn-ack ttl 61 vsftpd 2.3.4
25/tcp   open  smtp         syn-ack ttl 61
80/tcp   open  pop3         syn-ack ttl 61
443/tcp  open  https?       syn-ack ttl 61
1433/tcp open  ms-sql-s?    syn-ack ttl 61
1500/tcp open  http         syn-ack ttl 61 Apache httpd 2.4.49 ((Unix) PHP/5.6.40)
1501/tcp open  ssh          syn-ack ttl 61 OpenSSH 7.2p2 Ubuntu 4ubuntu2.1 (Ubuntu Linux; protocol 2.0)
1503/tcp open  http         syn-ack ttl 61 Apache httpd 2.4.57 ((Unix) mod_wsgi/4.9.4 Python/3.10.12)
1521/tcp open  ftp          syn-ack ttl 61 Serv-U ftpd 6.4
1524/tcp open  ssh          syn-ack ttl 61 Dropbear sshd 2016.74 (protocol 2.0)
1533/tcp open  ftp          syn-ack ttl 61 FileZilla ftpd 0.9.41 beta
2121/tcp open  ccproxy-ftp? syn-ack ttl 61
2222/tcp open  ssh          syn-ack ttl 62 OpenSSH 8.9p1 Ubuntu 3ubuntu0.10 (Ubuntu Linux; protocol 2.0)
2301/tcp open  redis        syn-ack ttl 61 Redis key-value store
2323/tcp open  ftp          syn-ack ttl 61 vsftpd 2.3.4
3000/tcp open  http         syn-ack ttl 61 nginx
3306/tcp open  http         syn-ack ttl 61 nginx
4111/tcp open  ssh          syn-ack ttl 61 Dropbear sshd 2016.74 (protocol 2.0)
4125/tcp open  http         syn-ack ttl 61 Apache httpd 2.4.49 ((Unix) PHP/5.6.40)
4126/tcp open  ftp          syn-ack ttl 61 Serv-U ftpd 6.4
4129/tcp open  ssh          syn-ack ttl 61 libssh 0.8.3 (protocol 2.0)
5432/tcp open  http         syn-ack ttl 61 nginx
5730/tcp open  unieng?      syn-ack ttl 61
6667/tcp open  http         syn-ack ttl 61 nginx
8008/tcp open  http         syn-ack ttl 61 nginx
8080/tcp open  http         syn-ack ttl 61 Apache httpd 2.4.49
8082/tcp open  http         syn-ack ttl 61 nginx
8443/tcp open  https-alt    syn-ack ttl 61 nginx/1.25.3 
8888/tcp open  http         syn-ack ttl 61 nginx
9090/tcp open  http         syn-ack ttl 61 nginx
9200/tcp open  http         syn-ack ttl 61 Werkzeug httpd 3.1.9 (Python 3.12.16)
```

# HTTP - 1503
<img width="935" height="327" alt="Screenshot_2026-12-18_22-12-28" src="https://github.com/user-attachments/assets/e0414a09-7dc5-4b28-813d-f122fbea1e52" />
-> search for node directory?

# HTTP - 3000 (Creds require)
<img width="1063" height="363" alt="Screenshot_2026-12-18_22-13-18" src="https://github.com/user-attachments/assets/47a4ab92-13bf-4b9c-8e43-4438090cca98" />

# HTTP - 3306
<img width="1914" height="877" alt="Screenshot_2026-12-18_22-14-15" src="https://github.com/user-attachments/assets/447eb916-49b5-4cc0-aa64-e0c5b6a6a1d5" />
-> Status of nodes; 14 in totals
# HTTP - 4125 (Internal portal)
<img width="902" height="245" alt="Screenshot_2026-12-18_22-15-06" src="https://github.com/user-attachments/assets/31de3416-d80b-41b9-b12a-25dbd4ae0e05" />

# HTTP - 5432
<img width="1735" height="873" alt="Screenshot_2026-12-18_22-16-25" src="https://github.com/user-attachments/assets/f690aad8-8bb4-45a7-badf-5e91d14f952e" />
-> wiki page of cyber stream

<img width="751" height="339" alt="Screenshot_2026-12-18_22-29-48" src="https://github.com/user-attachments/assets/236c79e3-e122-4cfd-b55a-c57dac8e1888" />
<img width="799" height="364" alt="Screenshot_2026-12-18_22-28-52" src="https://github.com/user-attachments/assets/db83c1b6-f1e6-446c-a0b7-fe32702ae701" />
<img width="764" height="407" alt="Screenshot_2026-12-18_22-30-41" src="https://github.com/user-attachments/assets/f008eb2d-3e3f-4f5e-8ae0-c5b53046f4ed" />

> Early service accounts (e.g. backup, ops_svc) were once stored in a flat file. All of these were rotated after the cutover — any credentials you find referencing them are stale and will not authenticate. ops_svc no longer has an interactive login at all; auth is key-based. Secrets now live in The Vault as references, never values.

# HTTP - 6667 -> Restricted

# HTTP - 8080
<img width="856" height="285" alt="Screenshot_2026-12-18_22-17-26" src="https://github.com/user-attachments/assets/6bc2219f-f958-4255-a3a7-8a02f5c61d14" />

# HTTP - 8082
<img width="1912" height="876" alt="Screenshot_2026-12-18_22-17-59" src="https://github.com/user-attachments/assets/18b81271-1a56-44d9-9a4b-c41fe2884c49" />

# HTTP - 8843
<img width="1699" height="782" alt="Screenshot_2026-12-18_22-19-15" src="https://github.com/user-attachments/assets/340eb35f-deb9-4c72-b5d5-795b1df3e400" />


# HTTP - 8888
<img width="1919" height="876" alt="Screenshot_2026-12-18_22-19-45" src="https://github.com/user-attachments/assets/98f35307-f59e-4f8a-b32e-84efc3c66335" />

# HTTP - 9090
<img width="1907" height="878" alt="Screenshot_2026-12-18_22-20-18" src="https://github.com/user-attachments/assets/cb593a36-5228-440b-a2cb-eb37fc9e8cd6" />

# HTTP - 9200
<img width="738" height="468" alt="Screenshot_2026-12-18_22-21-09" src="https://github.com/user-attachments/assets/34ba055d-b012-44a6-b41b-fadc1191e43e" />

# FTP - 2121 (Allow anonymous login)
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ ftp 10.49.169.203 2121
Connected to 10.49.169.203.
220 Cypher Stream archive (read-only).
Name (10.49.169.203:kali): anonymous
331 Username ok, send password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
229 Entering extended passive mode (|||30014|).
125 Data connection already open. Transfer starting.
-rw-r--r--   1 root     root           66 Dec 19 03:39 README.txt
-rw-r--r--   1 root     root           49 Dec 19 03:39 manifest-2021.txt
226 Transfer complete.
ftp> get manifest-2021.txt
local: manifest-2021.txt remote: manifest-2021.txt
229 Entering extended passive mode (|||30013|).
125 Data connection already open. Transfer starting.
100% |******************************************************************|    49        1.29 MiB/s    00:00 ETA
226 Transfer complete.
49 bytes received in 00:00 (180.57 KiB/s)
ftp> 
```

```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ cat manifest-2021.txt 
archived ransom manifest batch 2021 — redacted
                                                                                                               
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ cat README.txt       
Cypher Stream cold archive. Read-only. Historical manifests only.
```
-> nothing special here
# FTP - 1521
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ ftp 10.49.169.203 1521   
Connected to 10.49.169.203.
220 Serv-U FTP Server v6.4 ready.
Name (10.49.169.203:kali): anonymous
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
229 Entering Extended Passive Mode (|||48921|)
ftp: Can't connect to `10.49.169.203:48921': Connection refused
530 Please login with USER and PASS.
ftp: Can't bind for data connection: Address already in use
ftp> pwd
421 Service not available, remote server has closed connection.
Unable to determine remote directory
ftp> exit
```
-> cannot get anything 

# FTP - 1533 
-> do not allow anonymous login
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ ftp 10.49.169.203 1533
Connected to 10.49.169.203.
220 FileZilla Server 0.9.41 beta
Name (10.49.169.203:kali): anonymous
331 Please specify the password.
Password: 
530 Login incorrect.
ftp: Login failed
ftp> 
```

# Redis - 2301
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ redis-cli -h 10.49.169.203 2301
Could not connect to Redis at 10.49.169.203:6379: Connection refused
```

# FTP - 2323
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ ftp 10.49.169.203 2323         
Connected to 10.49.169.203.
220 (vsFTPd 2.3.4)
Name (10.49.169.203:kali): anonymous
421 Service not available, remote server has closed connection.
ftp: Login failed
ftp> exit
```

# FTP - 4126
```
┌──(venv)─(kali㉿kali)-[~/THM/SQ6]
└─$ ftp 10.49.169.203 4126
Connected to 10.49.169.203.
220 Serv-U FTP Server v6.4 ready.
Name (10.49.169.203:kali): anonymous
331 Please specify the password.
Password: 
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
229 Entering Extended Passive Mode (|||48921|)
ftp: Can't connect to `10.49.169.203:48921': Connection refused
530 Please login with USER and PASS.
ftp: Can't bind for data connection: Address already in use
ftp> exit
221 Goodbye.
```




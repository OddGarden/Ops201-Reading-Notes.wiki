# [UpGuard: What is an SMB Port + Ports 445 and 139 Explained](https://www.upguard.com/blog/smb-port)

SMB Protocol stands for Server Message Block Protocol. This is how the client and sever communicate. Sharing access to files, printers, serial ports, data and authenication are some of the uses of this protocol.

## How Does SMB Protocol work:
> The first step is to have the client make a request to the server. The server will respond accordingly. This is called a request-response protocol. Once a connection is established, users are able to open, read, move, create and update files on the server. 
>
> SMB was initially designed to turn a local file access to a networked file system. 
>
> CIFS (Common Internet File System) runs over TCP on port 445. It's existence is an attempt to add more features to the the SMB protocol like symbolic links, large files and hard links without the need of a transport (NetBIOS). However, this resulted in network performance issues.
>
> SMB continues to be refined. The latest SMB 3.0 has more functionality, improved performance and security enhancements. 

## What are the SMB Protocol Dialects?
> After the initial SMB protocol was created, there have been different dialects (versions) that have sprunk up to meet the constantly changing network requirements. 
>
> ### SMB 1.0 (1983)
> The original protocol created by IBM for the specific purposes of file sharing in DOS. 
>
> It introduced  [opportunistic locking](https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/oplock-overview) as a clien-side caching mechanism designed to redude network traffic. Caching is basically a temporary storage of frequently accessed data. It reduces the need to fetch data from the server each and everytime. 
>
> ### Samba (1992)
> It is an implementation of SMB protocol and MS Active Directory for Unix/Linux systems and distros. 
>
>It supports file sharing, print services, authentication/authorization, name resolution and service announcements between Linux/Unix servers and Windows clients.
> 
> ### CIFS (1996)
> It added features to the existing SMB Protocol such as sharing larger file sizes, symbolic links, hard links and transport directly over TCP
>
> ### Netsmb (2004)
> Designed for BSD OS (Berkley Software Distribution) which is an open source unix-like OS
>
> Netsmb is used as a kernel SMB communicator. Referenced: [Netsmb Manual Pages](https://man.netbsd.org/NetBSD-8.0/netsmb.4)



## Things I want to know more about
> * What is DOS INT 21h?
> * What is NetBIOS?
> * What is a LAN Manager
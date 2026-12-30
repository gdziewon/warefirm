# TL-WR841ND Version 7.0 hardware hacking

The task was to gain root access to the routers shell.

![TL-WR841ND board](img/board.jpg)

### Tools used

|Tools   | Purpose   |
|--------|-----------|
| CH341A programmer | Dumping flash memory |
| flashrom | Interfacing with CH341A programmer |
| binwalkv3 | Analyzing and extracting flash dump |
| FT232 USB-to-UART | Decoding UART signals to USB |
| minicom | Interfacing with serial device |
| John the Ripper | Cracking password hash |

> *Note:* CH341A was modified to output 3.3V instead of 5V, more details [here](https://sawyershepherd.org/post/solderless-ch341ab-fix-5v-to-33v-data-lines/).

## UART

Identifying UART port is simple on this board, there is a sole 4-pin connector present.
On one pin 3.3V can be measured (VCC - we will ignore it), while on the other there is fluctuating voltage while booting (our TX!).
None of the pins was grounded, so let's steal ground from antenna pad.

![UART](img/uart-closeup.jpg)

After connecting we can see U-Boot 1.1.4 running.
It starts Linux kernel version **2.6.15--LSDK-7.3.1.41** which prompts us for username and password.
What now?

## Firmware

Whole firmware of this machine is on S25FL032P flash memory. First I connected CH341A to it using programmer clips, but flashrom failed to identify the chip - probably due to *back-powering*, as LEDs on the board were blinking while the programmer was powered on.
I desoldered the chip and tried again, this time flashrom successfully identified the memory to be of "S25FL032A/P" type. Read the chip multiple times to confirm identical checksums.
Binwalk analysis showed, among others, squashfs root filesystem, this is what we are after.

```text
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
DECIMAL                            HEXADECIMAL                        DESCRIPTION
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
109616                             0x1AC30                            CRC32 polynomial table, big endian
131072                             0x20000                            TP-Link firmware header, kernel load address: 0x200080, kernel entry point: 0xF01B80, header size: 512 bytes
131584                             0x20200                            gzip compressed data, original file name: "vmlinux.bin", operating system: Unix, timestamp: 2010-09-03 04:39:10, 
                                                                      total size: 865807 bytes
1179648                            0x120000                           SquashFS file system, big endian, version: 3.1, compression: unknown, inode count: 435, block size: 65536, image 
                                                                      size: 2107137 bytes, created: 2010-09-29 08:11:18
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

Then binwalk was able to successfully extract the filesystem. There we can find `/etc/shadow` file, which should contain password hashes for users on the system.

```text
root:$1$$zdlNHiCDxYDfeF4MZL.H3/:10933:0:99999:7:::
Admin:$1$$zdlNHiCDxYDfeF4MZL.H3/:10933:0:99999:7:::

...
```

Interestingly besides root, there is an `Admin` user, sharing the same hash.

## Cracking

Routers like these rarely have complicated password for root user (why would they right...), so we can try cracking it using John the Ripper with its default wordlist.
`$1$` identifies the algorithm to be MD5-crypt.

```text
❯ OMPI_MCA_accelerator=rocm john --format=md5crypt hash.txt  
Using default input encoding: UTF-8
Loaded 1 password hash (md5crypt, crypt(3) $1$ (and variants) [MD5 128/128 AVX 4x3])
Will run 16 OpenMP threads
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Warning: Only 56 candidates buffered for the current salt, minimum 192 needed for performance.
Proceeding with wordlist:/usr/share/john/password.lst, rules:Wordlist
Warning: Only 172 candidates left, minimum 192 needed for performance.
Proceeding with incremental:ASCII
5up              (root)
1g 0:00:02:02 DONE 3/3 (2026-12-28 22:21) 0.008167g/s 690851p/s 690851c/s 690851C/s 5-c..samsta05
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```

John managed to crack it - **5up** it is.

## The end

Now with memory again resoldered in place, we reconnect to UART and try the credentials we found.

```text
 TL-WR841N mips #1 Fri Sep 3 12:39:00 CST 2010 (none)                                      
TL-WR841N login: root                                                                      
Password:                                                                                  
Jan  1 00:33:19 login[603]: root login  on `ttyS0'                                         
                                                                                           
                                                                                           
                                                                                           
BusyBox v1.01 (2010.09.17-01:36+0000) Built-in shell (msh)                                 
Enter 'help' for a list of built-in commands.                                              

# 
```
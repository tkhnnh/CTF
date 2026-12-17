Link : [SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)

# Enumeration
First let get the video
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ curl -s 'https://tryhackme-vm-upload.s3.eu-west-1.amazonaws.com/challenge-1794812965658.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIA2YR2KKQM72S2IX6B%2F20261217%2Feu-west-1%2Fs3%2Faws4_request&X-Amz-Date=20261217T083422Z&X-Amz-Expires=120&X-Amz-Signature=9f19ae6be8da5d4593738e702fa713b7241eb039cb60b6b02db1907b6338deae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject' -o file.mp4

```

Then I use `strings` utility to filter out specific strings
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ strings file.mp4           
<SNIP>
?free
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
;Ic:L
<SNIP>
```

Now it said that 64 overwrite, elf format. Convert the found string to raw elf file
Let's get the 64 header into a file
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ echo "7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000" | xxd -r -p > magicbyte.bin
```
Then if we change the file type still the file format wont be different thanks to magic bytes
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ mv file.mp4 game               
                                                                                                                   
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ ll
total 9628
-rw-rw-r-- 1 kali kali 9853382 Dec 17 03:36 game
-rw-rw-r-- 1 kali kali      64 Dec 17 03:53 magicbyte.bin
                                                                                                                   
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ file game    
game: ISO Media, MP4 Base Media v1 [ISO 14496-12:2003]

````

Now, let write the elf header into the `game`
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ python3 -c 'with open("game", "r+b") as f: f.write(open("magicbyte.bin", "rb").read(64))'

```

# Running the game
```
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ chmod +x game
                                                                                                                   
┌──(kali㉿kali)-[~/THM/SQ2]
└─$ ./game       

```
```
╔══════════════════════════════════════════════════════════════════════════════╗
║                ▄█▄             ▄█▄                                           ║
║                █ ▀             ▀ ▀            █▄ ▄█                          ║
║                ██▄█  ▄      █ █▄█  ▄█▄      █ █▀█▀█ █▄                       ║
║                █ █  █▀█  ▄  █  ▀ ▄ █ ▀     ▄█ █   █  ██  ▄█                  ║
║                █ ▀  █▄ ▄ ██▄█  ▄█▀ █  █ █▄ ▀█ █   █  █  ██                   ║
║                ▀  █ █▀██ █ ▀█ █▀   ▀  █ █▀█ █ █   █  █   █                   ║
║                     █  █ █  █       █▄█ █   █       ██   █                   ║
║                        █ █           ▀  █            ▀█  █                   ║
║                        ▀ ▀              █                ▀                   ║
║                                                                              ║
║                                                                              ║
║                                  BCD FGHIJ                                   ║
║                                                                              ║
║                                  B C D  A                                    ║
║                                                                              ║
║                                     @                                        ║
║                                                                              ║
║                                                                              ║
║                                                                              ║
║          To get the flag, push crates A B C D onto letter tiles.             ║
║           Their final positions must ascend from left to right.              ║
║               For example, the flag could read:   ACB  FCHDJ                 ║
║                                                                              ║
║                ↑↓←→/wasd move   u/z undo   r reset   q quit                  ║
║                                                                              ║
║                                                                              ║
║                                                                              ║
║                                                                              ║
║                 See you in the next challenge.  Or not...                    ║
```


After few try and errors -> BCABGHCD


# Link : [FactCheck](https://learn.cylabacademy.org/library/416?page=2&category=3&difficulty=2)

With this challenge, first I have to do the Triage checking to the downloaded binary file
```
$ file bin            
bin: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=d134239fc06b6e50d2b04696cac10504a052fcfd, for GNU/Linux 3.2.0, not stripped
```

So the file is an executable file which is not stripped (potentially has some useful debugging symbols). Since this file is quite small so I just chucked it into [dogbolt.org](https://dogbolt.org/) which is a website with multiple decompling tools

### Hex Rays
```
int __fastcall main(int argc, const char **argv, const char **envp)
{
  __int64 v3; // rdx
  __int64 v4; // rsi
  __int64 v5; // rdx
  __int64 v6; // rsi
  __int64 v7; // rdx
  __int64 v8; // rsi
  __int64 v9; // rdx
  __int64 v10; // rsi
  __int64 v11; // rdx
  __int64 v12; // rsi
  __int64 v13; // rdx
  __int64 v14; // rsi
  __int64 v15; // rdx
  __int64 v16; // rsi
  __int64 v17; // rdx
  __int64 v18; // rsi
  __int64 v19; // rdx
  __int64 v20; // rsi
  __int64 v21; // rdx
  __int64 v22; // rsi
  __int64 v23; // rdx
  __int64 v24; // rsi
  __int64 v25; // rdx
  __int64 v26; // rsi
  __int64 v27; // rdx
  __int64 v28; // rsi
  __int64 v29; // rdx
  __int64 v30; // rsi
  __int64 v31; // rdx
  __int64 v32; // rsi
  __int64 v33; // rdx
  __int64 v34; // rsi
  int v35; // ebx
  char v37; // [rsp+Fh] [rbp-241h] BYREF
  _BYTE v38[32]; // [rsp+10h] [rbp-240h] BYREF
  _BYTE v39[32]; // [rsp+30h] [rbp-220h] BYREF
  _BYTE v40[32]; // [rsp+50h] [rbp-200h] BYREF
  _BYTE v41[32]; // [rsp+70h] [rbp-1E0h] BYREF
  _BYTE v42[32]; // [rsp+90h] [rbp-1C0h] BYREF
  _BYTE v43[32]; // [rsp+B0h] [rbp-1A0h] BYREF
  _BYTE v44[32]; // [rsp+D0h] [rbp-180h] BYREF
  _BYTE v45[32]; // [rsp+F0h] [rbp-160h] BYREF
  _BYTE v46[32]; // [rsp+110h] [rbp-140h] BYREF
  _BYTE v47[32]; // [rsp+130h] [rbp-120h] BYREF
  _BYTE v48[32]; // [rsp+150h] [rbp-100h] BYREF
  _BYTE v49[32]; // [rsp+170h] [rbp-E0h] BYREF
  _BYTE v50[32]; // [rsp+190h] [rbp-C0h] BYREF
  _BYTE v51[32]; // [rsp+1B0h] [rbp-A0h] BYREF
  _BYTE v52[32]; // [rsp+1D0h] [rbp-80h] BYREF
  _BYTE v53[32]; // [rsp+1F0h] [rbp-60h] BYREF
  _BYTE v54[40]; // [rsp+210h] [rbp-40h] BYREF
  unsigned __int64 v55; // [rsp+238h] [rbp-18h]

  v55 = __readfsqword(0x28u);
  std::allocator<char>::allocator(&v37, argv, envp);
  std::string::basic_string(v38, "picoCTF{wELF_d0N3_mate_", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v4, v3);
  std::string::basic_string(v39, "3", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v6, v5);
  std::string::basic_string(v40, "5", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v8, v7);
  std::string::basic_string(v41, "9", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v10, v9);
  std::string::basic_string(v42, "3", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v12, v11);
  std::string::basic_string(v43, "4", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v14, v13);
  std::string::basic_string(v44, "b", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v16, v15);
  std::string::basic_string(v45, "a", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v18, v17);
  std::string::basic_string(v46, "e", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v20, v19);
  std::string::basic_string(v47, "f", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v22, v21);
  std::string::basic_string(v48, "d", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v24, v23);
  std::string::basic_string(v49, "b", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v26, v25);
  std::string::basic_string(v50, "2", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v28, v27);
  std::string::basic_string(v51, "6", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v30, v29);
  std::string::basic_string(v52, "8", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v32, v31);
  std::string::basic_string(v53, "3", &v37);
  std::allocator<char>::~allocator(&v37);
  std::allocator<char>::allocator(&v37, v34, v33);
  std::string::basic_string(v54, "8", &v37);
  std::allocator<char>::~allocator(&v37);
  if ( *(char *)std::string::operator[](v40, 0) <= 65 )
    std::string::operator+=(v38, v50);
  if ( *(_BYTE *)std::string::operator[](v51, 0) != 65 )
    std::string::operator+=(v38, v53);
  if ( "Hello" == "World" )
    std::string::operator+=(v38, v41);
  v35 = *(char *)std::string::operator[](v42, 0);
  if ( v35 - *(char *)std::string::operator[](v46, 0) == 3 )
    std::string::operator+=(v38, v42);
  std::string::operator+=(v38, v41);
  std::string::operator+=(v38, v44);
  if ( *(_BYTE *)std::string::operator[](v45, 0) == 71 )
    std::string::operator+=(v38, v45);
  std::string::operator+=(v38, v43);
  std::string::operator+=(v38, v52);
  std::string::operator+=(v38, v39);
  std::string::operator+=(v38, v47);
  std::string::operator+=(v38, 125);
  std::string::~string(v54);
  std::string::~string(v53);
  std::string::~string(v52);
  std::string::~string(v51);
  std::string::~string(v50);
  std::string::~string(v49);
  std::string::~string(v48);
  std::string::~string(v47);
  std::string::~string(v46);
  std::string::~string(v45);
  std::string::~string(v44);
  std::string::~string(v43);
  std::string::~string(v42);
  std::string::~string(v41);
  std::string::~string(v40);
  std::string::~string(v39);
  std::string::~string(v38);
  return 0;
}
```
This format is much more easier to read than other decompiled tools.
Core Mechanism of the file:

The first part of the flag is stored in the variable called `v38`. From `v39` to `v54` increment, each variable contains a character.
After that, we encounter the if statement, which comparing the hex value of `v40` is equal to or less than 65 or not? if yes, add `v50` to `v38`
Then comparing the value of `v51` is different from 65 in hex or not? if yes, add `v53` to `v38`
If the string "Hello" is equal to the string "World" -> add `v41` to `v38`
Assigning `v35` equals to the value of `v42`. Checking if `v35` - `v46` is equal to 3 then add `v42` to `v38`.
Consecutively add `v41` and `v44` to `v38`.
Then checking if `v45` is equal to 75 in hex, if it is add `v45` to `v38`
Add these values to `v38` in order, `v43`, `v52`, `v39`, `v47`, then append '}' at the end 

Here is the reverse code in python to find the flag
```
v38 = 'picoCTF{wELF_d0N3_mate_'
v39 = '3'
v40 = '5'
v41 = '9'
v42 = '3'
v43 = '4'
v44 = 'b'
v45 = 'a'
v46 = 'e'
v47 = 'f'
v48 = 'd'
v49 = 'b'
v50 = '2'
v51 = '6'
v52 = '8'
v53 = '3'
v54 = '8'

if ord(v40) <= 65:
    v38+=v50

if ord(v51) != 65:
    v38+=v53
    
if "Hello" == "World":
    v38 +=v41

v35 = v42
if (ord(v35) - ord(v46)) == 3:
    v38 += v42

v38+=v41
v38+=v44

if ord(v45) == 71:
    v38+=v45

v38+=v43
v38+=v52
v38+=v39
v38+=v47
v38+=chr(125)

print(v38)
```


Happy Hacking#@$@!#$

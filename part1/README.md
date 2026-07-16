# Linux Binary Exploitation

This repository contains educational Linux x86 binary exploitation exercises completed as part of an Operating Systems and Security course. The project explores classic memory corruption vulnerabilities and demonstrates exploit development techniques in a controlled environment.

## Part 1 – Stack Overflow Exploit

This part focuses on analyzing and exploiting a vulnerable Linux x86 ELF binary. Using GDB, the vulnerable function was identified, the stack layout was analyzed, and the exact offset to the saved instruction pointer (EIP) was determined. Two exploits were then developed: the first redirected execution to a hidden function within the binary, while the second redirected execution to custom x86 shellcode that prints my name and student ID. The project demonstrates stack buffer overflow exploitation, control-flow hijacking, shellcode development, and basic reverse engineering techniques.

## Part 2 – Return-to-libc Attack

A custom vulnerable Linux x86 program was developed and exploited using the Return-to-libc technique. The exploit first redirected execution to `system("/bin/sh")` to spawn a shell, and was later modified to invoke another libc function (`printf`) while keeping the stack non-executable (NX/DEP enabled).

## Technologies

- C
- x86 Assembly
- Linux
- GDB
- ELF Binaries
- Stack Buffer Overflow
- Shellcode
- Return-to-libc
- Python

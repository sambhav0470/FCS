## Fundamentals of Computer Science — Practical Work

This repository contains the practical work for **Fundamentals of Computer Science** (Course Code: **26CSE0107**). The practicals introduce Linux command-line use, C programming tools, operating-system concepts, Git, virtualization, and cloud computing.

## Practical File

[Open the practical file](2610990470_Sambhav.pdf)

## What You’ll Learn

- Use Ubuntu commands to manage files, directories, users, and system information.
- Compile and run C programs with GCC, including multi-file programs built with a Makefile.
- Explore processes, memory allocation, and system performance using Linux tools and C system calls.
- Use Git and GitHub to track, share, and synchronize project changes.
- Understand cloud service and deployment models, and work with virtual machines.

## Practical List

### Linux and C tools

1. Install Ubuntu in VirtualBox and compile a C program with GCC.
2. Inspect file timestamps, use `touch`, and build a multi-file C project with `make`.
3. Navigate the Linux filesystem and manage files with commands such as `cp`, `mv`, and `rm`.
4. View file contents and locate command binaries and documentation.
5. Create directories and compare logical and physical paths.
6. Navigate directories and remove empty directory trees safely.
7. Inspect user identity, groups, terminal sessions, and `sudo` privileges.
8. Explore system information, memory, date and calendar commands, help, and history.

### Processes and memory

9. Create processes with `fork()` and replace a process image with `exec()`.
10. Synchronize parent and child processes with `wait()` and read exit status.
11. Monitor memory and observe heap changes with `sbrk()`.
12. Explore `malloc()`, `brk()`, `mmap()`, and virtual versus resident memory.
### Git, GitHub, and command-line practice

13. Install and configure Git, then initialize a repository.
14. Stage and commit changes, inspect diffs, and review commit history.
15. Manage files and directories from the Linux command line.
16. Inspect file segments and use terminal help and manual pages.
17. Link a local repository to GitHub and push commits.
18. Clone a remote repository and synchronize changes with `fetch` and `pull`.

### Cloud computing and virtualization

19. Compare the IaaS, PaaS, and SaaS service models.
20. Compare public, private, hybrid, and community cloud deployment models.
21. Provision and configure a virtual machine in Google Compute Engine.
22. Connect to a cloud VM using SSH and run Linux administration commands.
23. Compare Type 1 and Type 2 hypervisors and create a guest VM in VirtualBox.
24. Install an Ubuntu guest, inspect the system, and manage a VM snapshot.
25. Monitor processes and CPU activity with `top`, `htop`, and a simulated workload.
26. Inspect memory and disk I/O performance with `free`, `vmstat`, and `iostat`.

## Tools and Environment

- Ubuntu Linux, installed directly or in Oracle VM VirtualBox
- GCC and GNU Make for compiling C programs
- Git and a GitHub account for repository exercises
- AWS and Google Cloud consoles for cloud computing exercises

Linux-specific programs and commands should be run in Ubuntu. Programs using `fork()`, `exec()`, or `sbrk()` rely on Linux/POSIX behavior and may not compile or run as written in native Windows.

## Suggested Workflow

1. Read the objective and procedure for a practical.
2. Run the commands or compile the program in the stated environment.
3. Compare your output with the practical file and note any differences.
4. Save your source files and screenshots or output required for submission.

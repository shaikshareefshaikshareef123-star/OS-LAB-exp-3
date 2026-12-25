# OPERATING SYSTEMS LAB
## Experiment No: 3
### System Calls and File Copying Using Python

**Student Name:** Shaik Shareef  
**Roll Number:** 25MVCSMR0440  
**Year & Semester:** II-II  
**Section:** E  
**Department:** Artificial Intelligence and Machine Learning  
**Subject:** Operating Systems Lab

---

## AIM
To write and execute programs using process system calls such as fork(), exec(), wait(), getpid(), and getppid(), and perform file copying operations.

## COMMANDS USED

### 1. Directory and Environment Setup

- `mkdir -p OS_Practicals/practical3` – Create a directory.
- `cd OS_Practicals/practical3` – Navigate to the directory.
- `pwd` – Display the current working directory.
- `python3 --version` – Check Python version.
- `gcc --version` – Check GCC version.

### 2. Process Information

**Filename:** process_info.py

```python
import os

print("Process ID:", os.getpid())
print("Parent Process ID:", os.getppid())
```

### 3. Fork System Call

**Filename:** fork_demo.py

```python
import os

print("Parent Process")
print("Parent PID:", os.getpid())

pid = os.fork()

if pid == 0:
    print("Child Process")
    print("Child PID:", os.getpid())
    print("Parent PID:", os.getppid())
else:
    print("Child PID:", pid)
```

### 4. Wait System Call

**Filename:** wait_demo.py

```python
import os
import time

pid = os.fork

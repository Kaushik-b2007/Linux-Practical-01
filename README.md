# 🐧 Practical 1: Introduction to Linux Terminal and Basic Commands

**Institute:** S. B. Jain Institute of Technology, Management & Research, Nagpur  
**Subject:** Linux/Unix Shell Scripting Lab  
**Subject Code:** N-SECIT401P  
**Academic Session:** 2026–27

---

## 🎯 Aim

To become familiar with the Linux terminal, shell environment, filesystem navigation, and essential commands for creating and managing files and directories.

## 🛠️ Software / Tools Required

- Ubuntu Linux
- Bash Terminal
- Nano Text Editor
- Killercoda Online Terminal (for practice)

## 📚 Concepts Covered

- Linux Terminal and Shell
- Linux File System
- Directory Navigation
- File Creation and Management
- Basic Linux System Information
- File Copying, Renaming and Deletion

## 💻 Commands Used

| No. | Command | Description |
|---|---|---|
| 1 | `pwd` | Displays the current working directory |
| 2 | `whoami` | Displays the logged-in username |
| 3 | `date` | Displays the current date and time |
| 4 | `uname -a` | Displays system information |
| 5 | `ls` | Lists files and directories |
| 6 | `ls -la` | Lists all files, including hidden files |
| 7 | `cd ~` | Navigates to the home directory |
| 8 | `mkdir -p` | Creates directories |
| 9 | `touch` | Creates an empty file |
| 10 | `echo` | Writes text into a file |
| 11 | `cat` | Displays file contents |
| 12 | `cp` | Copies a file |
| 13 | `mv` | Renames or moves a file |
| 14 | `rm` | Removes a file |
| 15 | `cd ..` | Navigates to the parent directory |

## ⚙️ Procedure

### Step 1: Check Current Directory
```bash
pwd
```

### Step 2: Display Username
```bash
whoami
```

### Step 3: Display Date and Time
```bash
date
```

### Step 4: Display System Information
```bash
uname -a
```

### Step 5: List Files and Directories
```bash
ls
ls -la
```

### Step 6: Create Project Directory
```bash
cd ~
mkdir -p ~/NSECIT401P/Practical01
cd ~/NSECIT401P/Practical01
```

### Step 7: Create a Text File
```bash
touch introduction.txt
```

### Step 8: Write and Display Text
```bash
echo "Linux shell scripting laboratory" > introduction.txt
cat introduction.txt
```

### Step 9: Copy the File
```bash
cp introduction.txt introduction_backup.txt
```

### Step 10: Rename the Copied File
```bash
mv introduction_backup.txt copy_of_introduction.txt
```

### Step 11: Display File Information
```bash
ls -l
```

### Step 12: Remove the Copied File
```bash
rm copy_of_introduction.txt
```

### Step 13: Navigate to Parent Directory
```bash
cd ..
```

## 📂 Project Directory Structure

```text
NSECIT401P/
│
└── Practical01/
    │
    └── introduction.txt
```

## 📸 Practical Output

The following operations were successfully performed:

- Displayed the current working directory.
- Identified the logged-in user.
- Displayed date and system information.
- Created directories and text files.
- Wrote and displayed text.
- Copied and renamed files.
- Deleted the copied practice file.

## 🎓 Learning Outcomes

After completing this practical, I learned:

1. How to navigate the Linux filesystem using terminal commands.
2. How to create and manage files and directories.
3. How to view and modify file contents.
4. How to copy, rename and delete files.
5. How to check basic Linux system and user information.

## ✅ Conclusion

Successfully completed Practical 1 and gained practical knowledge of Linux terminal operations, filesystem navigation, and basic file and directory management commands.

---

**Submitted by:** Student of B.Tech  
**Institute:** S. B. Jain Institute of Technology, Management & Research, Nagpur  
**Academic Year:** 2026–27

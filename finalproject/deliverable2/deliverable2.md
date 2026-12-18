### Deliverable 2

# What Linux distribution and version did you install?
I installed Debian Linux with the KDE Plasma desktop environment.
# Why did you choose this distribution?
I chose Debian because of its reliability, stability, and reputation for being a dependable operating system. I also liked the KDE Plasma desktop environment because it is user-friendly and customizable.
# Did you completely replace the existing operating system or configure a dual-boot system?
I configured a dual-boot system instead of completely replacing my existing operating system. I used a USB flash drive to install Debian, allowing me to keep my original operating system.
# What partitioning scheme did you use?
I used a partitioning setup that allowed Debian and my existing operating system to coexist on the same computer. This made it possible to use a dual-boot configuration.
# Did you encounter any problems during installation? How did you resolve them?
I did not encounter any problems during the installation process. Everything went smoothly, and I was able to successfully install Debian with KDE Plasma using my USB flash drive.

### Screenshots
![photo](d1.jpeg)
![photo](d2.jpeg)
![photo](d3.jpeg)

![sc](sc1.png)
![sc](sc2.png)
![sc](sc3.png)
![sc](sc4.png)
![sc](sc5.png)

# What processor does your computer have?
AMD Ryzen 7 8845HS w/ Radeon 780M Graphics

# How much RAM is installed?
Mem: 13gi

# What storage devices are available?
name : nvme0n1 size 953.9G

# What graphics hardware does your computer use?
VGA compatible controller: Advanced Micro Devices INC

# What Linux kernel version is installed?
6.12.122+deb13-amd64
# What architecture does your operating system use (x86_64, ARM64, etc.)
x86_64

### Screenshots
![sc](sc6.png)
![sc](sc7.png)
![sc](sc8.png)

# What is a package manager?
Its a tool that installs,updates and removes software for you. It downloads the software and anything the software needs to run; an example of this command is (apt)

# What is a software repository?
Is an online storage location that holds software packages made for the linux system.

# What is the difference between updating the package list and upgrading installed packages?
Updating the package list only refreshes your computers list of what software is available and the newest versions
sudo apt update"
# How do you search for a software package?
You use apt search followed by a name or keyword: 
apt search figlet"

# How do you install a software package?
You would use sudo apt install followed by package name, sudo is needed because the installation changes the whole system.
"sudo apt install figlet"
# How do you remove a software package?
To uninstall use "sudo apt remove" followed by the package name.
This removes the program but keeps its settings files. to remove completely add "purge"
# How do you determine whether a package is already installed?
Look at the installed line, if it shows a version number the package is already installed.
"apt policy figlet"

### Screenshots
![sc](sc9.png)
![sc](sc10.png)
![sc](sc11.png)

# What is the root account?
The root refers to the administrator account in linux, it has full control over the whole system. root can read, edit, change or delete any files.
# What is the difference between root and a regular user?
A regular user can only work with their own files with restrictions, a normal user is not allowed to change system files or install software without permission. On the contrary root does not have any of these limiters.
# What does sudo do?
sudo allows a regular user to run one command with the power of root; for example one can use sudo to install without permission.
# What is a Linux group?
A linux group is a collection of users, groups allows permission to many users at once.
# What are file permissions?
They are rules that control who can read, write and execute a file or folder.
# What do read, write, and execute permissions mean?
- Read(r) means you can open and view the file, in a folder it means you can list the files inside.
- write(w) means you can change or delete the file.
- Execute(x) means you can run the file as a program or script.
# What does the chmod command do?
It changes the permission of a file or folder.
"chmod [permission] [file]"
# What does the chown command do?
chown changes who owns a file or folder, it can change the owner, the group or both.
"sudo chown [user]:[group] [file]

### Screenshots
![sc](sc12.png)


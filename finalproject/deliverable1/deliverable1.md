### Deliverable #1

### STEP 1 Hardware Research
Computer manufacturer and model: Lenovo IDEAPAD 5 2-in-1 (14",9)
CPU model and specifications: AMD Ryzen 7 8845HS w/ Radeon 780M graphics
Amount of installed RAM: 16.0 DDR5
Storage capacity and type (HDD or SSD): SSD (NVme) 1TB
Graphics hardware: AMD Radeon 780M Graphics
Network connectivity (Ethernet/Wi-Fi): MediaTek Wi-fi 6 MT7921 wireless lan card.
Any other relevant hardware specifications: Touch screen, backlit keyboard.

### Screenshot1
![Screenshot](screenshot1.png)

### STEP 2 Linux Research

### What is Linux?
Linux is a free, open-source operating system family built around the Linux kernel. It runs on everything from phones and servers to supercomputers and desktops. Anyone can view, modify, and share its source code.
### What is a Linux distribution?
is a complete, ready-to-install operating system built around the Linux kernel. It adds a desktop environment, system tools, a package manager, and pre-selected software. Examples are Ubuntu, Fedora, Debian, and Linux Mint.
### What are the differences between Linux and Windows?
- Cost and licensing; While linux is free and open source, windows is licensed and proprietary.
- Linux offers many distros and desktop environments. Windows is one product from Microsoft.
- Windows has the widest commercial software and game support. Linux uses repositories and package managers, and some Windows programs don't run natively.

### What Linux distributions are available for older computers?
Common choices are Lubuntu, Xubuntu, Linux Mint Xfce, Puppy Linux, antiX, Bodhi Linux, Peppermint OS, and Tiny Core Linux. They use lightweight desktops such as LXQt or Xfce, so they run on little RAM and older processors.
### Which Linux distribution are you planning to install, and why?
I plan to install Debian with the KDE Plasma desktop. Debian is one of the oldest and most respected distributions, and it's known for stability and security. why? KDE Plasma gives me a modern, highly customizable desktop that feels familiar to Windows users.
### What are the minimum hardware requirements for your selected distribution?
the recommended hardware to install debian is 2GB of RAM and 10GB of storage.
### What is a Linux kernel?
The kernel is the core of the operating system. It manages the CPU, memory, storage devices, and hardware drivers, and lets software talk to hardware. Linus Torvalds first released it in 1991.
### What is the difference between the Linux kernel and a Linux distribution?
The kernel is one component, the engine that handles hardware and system resources. A distribution is the whole package: the kernel plus the desktop environment, utilities, package manager, and applications. The kernel alone isn't usable by most people.
### What is a package manager?
A package manager is a tool that installs, updates, configures, and removes software, and automatically handles dependencies (other software a program needs)
### What is a Linux repository?
A repository is an online server that stores software packages and their metadata for a distribution. The package manager downloads software from these trusted sources, so you get verified, compatible software and updates without searching the web for installers.

### Sources
https://www.debian.org/

https://www.linuxmint.com/download.php

https://ubuntu.com/download/desktop

### STEP 3 Installation

# How will you obtain the Linux installation ISO?
Download the ISO from the distribution's official website : debian.org.
# How will you create a bootable USB drive?
The first step is to get a clean flash drive "3.1" for faster downloads speeds. The second step is to plug in the flash drive into a working computer. To continue you must visit the official website for the distribution you want to install, find the version you want to download and start the installation process, now once the iso file is downloaded do not open it just yet!! First go to https://rufus.ie/en/ to create an installer, once rufus is installed you can open the software and select the USB flash drive under "Device" and click "Select" to choose the Debian ISO. This turns the flash drive into a bootable Debian installer, once the previous step in done all that follows is to boot up the system by accessing the computers BIOS system.
# How will you access the computer's BIOS/UEFI?
To access the computer BIOS you have to restart the computer while holding the "F12" key, this will open up the BIOS from the computer.
# How will you configure the computer to boot from USB?
In the BIOS I"ll open the Boot menu and move the USB drive to the top of the boot order, or I'll use the one-time boot menu (F12) to select the USB drive adn start setting up.
# Will you completely replace Windows or configure a dual-boot system?
No!! I want to configure a dual-boot system, that way I keep Windows for programs and files I still need, and I can use Debian KDE Plasma for learning and daily work.
# What disk partitioning scheme do you intend to use?
I'll use the GPT partitioning scheme with UEFI. I'll shrink the Windows partition in Windows Disk Management first to free up space
# What precautions will you take before deleting the existing operating system?
- Back up all important files to an external drive or cloud storage.
- Create Windows recovery media, and note my Windows license or confirm it's tied to my Microsoft account.
- Recovery key
- Make sure the hardware is plugged in during the installation.

### STEP 4 Implementation Plan

- To configure the system use in the terminal " sudo apt update && sudo apt full-upgrade "
- Install essential software and programs : sudo apt install build-essential git curl wget vim htop vlc libreoffice python3-pip python3-venv 
- Set up a git account or use an existing one for reference : " git config --global user.name "Your Name"
git config --global user.email "you@example.com"
ssh-keygen -t Jd25519
- Explore the system and become familiarize with the KDE plasma interface.
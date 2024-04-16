Learning 👍 : 

Memory management :

* Virtual memory is equal speed with physical memory..
* Virtual memory divided into small chunks called pages.. physical memory divided into frames..
* pages are mapped to frames using a page table..
* Linux stores page table in CPU cache.sometimes not all pages will fit in memory..
* linux will move the pages between memory and swap..
* Generates an interrupt called a page fault when page is not in memory..
* The MMU  is responsible for all aspects of memory mangement.. the mmu is integrated into the CPU, 
* MMU perfrom use of the RAM and cache
* Numa : Linux kernels are designed to support mulitprocessing --Hardware resource split between multiple cores..server machine have 2 or more CPU sokcets and memory banks associated with each CPU..
* you can access,manipulate and prioritize processes on linux using the numactl command..
* numa allows scaling and multi processing envirnoment..

**process is methods (stack,heap,data,code)**
* stack --used for static memory allocation
* heap --used for dynamic memory allocation
* data--stores any static or global variables if defined
* code is the instruction of the program..

**creating process --two ways can be done (using system(), fork() and exec())**
* system ()--create a sub process running the standard shell.. security risks.. very similar into a shell
* fork() --create a child process by making an exact copy of its parent process..

**Linux internals (Virtual file system) : File system is an abstraction layer,**
* what is file system- Linux has long defieners a file system as a heirachical collections of data organized directories,sub dir and files..
* But Linux also requires read,write,close
* VFS communicates with memory manager/PRocess sheduler/Network interface.. 
* VFS communucate with IPC through memory manager..
* how VFS works ? userspace (my applications) --Syscalls generic actions (read/write/close operations) --VFS
* kernel works with VFS to access the device driver 
* VFS responsible for implement file system, generic request to implement code for driver handle (device driver)Ext4,xfs etc..access the SSD,Nand etc..
* proc files : weird thing in linux, files in this dir do not exist until u access them,,actuvaly shared memory and no file i/o operations..
* the proc offers a snapshot into the state of the kernel and process it controls in userspace..	
* what about sys ? unlike proc, sys contains readble and writable data files.. known as kobjects..
* VFS provide information about how your system works thorough snoop tool.
* "vfsstat" show you every request for a file system in real time..

Linux Networking:
* OSI Layers : [Application/Presentation/Session (Applicaition)] ,Transport,Network (inter-Network),[Datalink,Physical (Link)]
* Internet protocal suite --Application layer (SSH,SMTP,HTTP,DNS,RIP,SNMP), Transport (TCP,UDP),Inter-Network (IP,ARP,ICMP,IGMP), Link(Ethernet,Wirelesee,Metro,RDMA)
* networking ports : TCP/UDP Layer (SSH-22, HTTP (80)
* IP- display and sets netowkr configuration
* ping - uses ICMP protocal to check connectiviety
* Host-converts domain name to ip-address
* Ethtool -kernel level netowkr utility
* Dig-Shows domain name information
* whois-displays domain name metadata(owners,admin etc)
* TCP/UDP :
* TCP protocal: sometimes called sock_stream, connetion orinented,Reliable delivery,packet order guranatee,three way handshake,requires more network bandwidth.
* UDP protocal: sometimes called sock_DGRAM,connectionaless,unreliable delivery,paket order,NOT guaranteed, there is no notion of a connection, requires less netwokr Bnadwidth
* Netowrk appliction models : Client-server model >Iterative model 2) concurrent model
* Linux Drivers: Some cards are intilegnet and can process packets internally before releasing them to the OS.
* linux kernel driver does all of encoding and decoding.

* IPC : inter process communications allows to process to communication with another process, Can be one of two types (Parent and child) (unrelated process)
* There are many mechanisams of IPC- Pipes,FiFO (first in first out),Message queues,Shared memory,Semaprone, Signals.
* shared memory is full duplex, either process cna read and/or write, most effecient type of IPC, it does not any kenrel intervention once the shared memory has been allocation/deallocation.
* processes must manage shared memory,
* what is race condition ?
* message queues :created by a syscall, message queues are managed by the kernel, once a message is read it is deleted from the queue by the kernel, each read and write creates a syscall to the kernel.
* message queues can have any number of read and write processess. if process one writes A,D,F process2 reads and receives message A, then A removed.process3 reads and receives message D, then removed.
* Semaphores :Semaphores are used to protect critical/common regions of memory shared between multiple processes. Semaprones are atomic structures of OS.
* Tow types of semaphores: Binary (only two states 0 and 1, locked/unlocked or available /unavaialbel), Counting semphores allow arbitary resource counters.hore
* Example of semaphore:when a process allocates a semaphore,it waits the other processes from access until the first process issues a release indicating it has completed its operation.
* the kernel then makes the semaphore available again for allocation.
* Signals :A signal is a notification of an event occurrence. if you perform kill -l for full list of signals used by Linux, Signals are generated by user,process or kernel.

* Linux syscalls: (subsystems)-The process scheduler, the memory manager,the virtual file system,the network interface, the inter-process communication.
* memory manager is depenedent on the VFS and IPC in kernel structure.
* VFS depeneded on the process sheduler,network interface,MM.. Process sheduler depended on MM, and IPC depenedent on process scheduler.
* kernel design:most OS are monolithic (linux).. the OS is a single executable file, kenrel binary image contains (MM,Process management,File system,Network,IPC)
* microkernel based OS :microkernel communicate by passing messages and handles message passing,interrupt handling, low level process management,I/O.
* other kinds of kernels (Exokernel,Hybrid kernel (combined of monolothic and micro) , Nano)
* System calls - A set of interfaces to interact with hardware, frees the uses from learning low level programing, increases system secutrity and portability of programs

* Process managment:
* Process : any running program is a process.
* Process ID : Each linux process is identified by a unique process number called PID.. and every process has a parent process id

* Memory management : Every executiibg process uses memory.. memory is sub-divided in OS, Application.
* Memory management is a task of the linux. MM may involve movement between (Primary RAM and secondry disk) (secondary dist and primary RAM)
* MM handles (Relocation,Protection,ssharing,logical Organizaition,Physical Organization)
* why Virtuval memory : If programs access physical memory we will face many problems-- may not have physical memory for all the programs run..programs will level holes in physical memory address space called fragmentation..
* no security, all programs can see all of physical memory..
* Virtuval Memory : The first computer to implement virtuval memory (Paging and Segmentation)
* Paging uses fixed size memory blocks. Segmemation uses varible sized memory blocks..

* Dynamic Kernel Module Support (DKMS) is a program/framework that enables generating Linux kernel modules whose sources generally reside outside the kernel source tree.
* The concept is to have DKMS modules automatically rebuilt when a new kernel is installed,
* This allows drivers and devices outside of the mainline kernel to continue working after a Linux kernel upgrade.

**Linux Filesystem: Root is administrator under root we have sub systems -->**
* Root --> /proc and /sys (VFS filesystme) proc provide complete OS state CPU information,file system mounts (lsof,strace,pmap)
* 	/sys --lower level kernel and hardware objects (allowing monitoring configurations (keyboard,mouse,network)
* 	/proc and /sys combined system observability, low level component interaction (performance tunning and Forensic traige)
* Root --> /run (system details, user sessions,logging daemons)
* Root --> /var (logs) hardware events, security issues, performance problems)
* Root --> /root (administrator activities)
* Root --> home (documents media and project)
* Root --> /etc (network authonitication services) /fstab, /ssh_config
* Root --> /Bin ---> Mount, ls,cd (OS modules)
* Root --> /usr (unix source reposiory ) /local/bin (wget and git) and /bin , /lib ( ld librarie paths) 
* Root --> /Sbin (utilies)
* Root--> /lib

* SOF (Sound Open Firmware) :Sound Open Firmware OS driver is responsible for loading firmware, loading configuration and managing firmware use cases. 
* Currently Sound Open Firmware has a driver for the Linux OS.
* The Sound Open Firmware driver code is dual licensed GPLv2 and BSD
* Audio driver architecture :The Sound Open Firmware (SOF)-based audio driver stack consists of an architecture-independent SOF driver core, an SOF DSP driver for Intel High Definition Audio (HD-Audio) platforms,
* an ALSA System-on-Chip (ASoC)-compliant audio codec driver, and a hardware-specific machine driver.
* Sound open Firmware :Sound Open Firmware (SOF) is an open source audio Digital Signal Processing (DSP) firmware infrastructure and SDK. SOF provides infrastructure, 
* real-time control pieces, and audio drivers. A generic SOF subsystem is implemented in Linux as a subsystem of ALSA ASoC.
* Firmware Loading and Booting:Firmware loading is performed using a dedicated DMA for code loading which is responsible for copying the FW into DSP memory.
* The DSP cores are powered up in a predetermined sequence and the host driver waits for the appropriate ROM init status to be written into the ROM status register to indicate initialization
* Then Host driver triggers to code loader DMA to start send firmware into DSP memory once FW booted DSP sends FW ready IPC message to notify the HOST.
* IPC processing:
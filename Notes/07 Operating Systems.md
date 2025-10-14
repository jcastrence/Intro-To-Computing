
### Overview
- Computer needs both hardware and software
- Operating system is software that controls hardware
- Sits in between hardware and application / user software
- Lowest layer of software
- Interface for user
### Ease of Use
- Environment for other software to run
- Let's developers focus on writing higher level code; don't need to worry about hardware
- Few operating systems
- Hard to maintain software across multiple operating systems
### 32 Bit vs 64 Bit
- Different CPUs can handle different amounts of instructions
- Different OS's compatible with different instruction sets
- Instruction Set
	- CPUs have clock speed / cpu speed
	- How many instructions executed per second (GHz) 1 billion hertz or instructions
	- Hardware and software can be compatible with 32 bits or 64 bits of instruction
	- 64 bit processor at 3GHz faster than 32 bit processor at 3GHz
- Memory
	- Memory addresses are numbers
	- 32 bit processors cap 4GB of memory (4294967296) 4 Billion bytes
	- 64 bit processor cap of memory (1.8446744e+19) 16 exabytes / 5 Billion GB

## Operating System Types
### Commercial
- Requires license
	- One license, one device
- Code is not open source, available to view
- Windows
	- One license, one device
	- Does not update on regular basis
	- About 5-6 years between Windows XP (2001) and Windows Vista (2006)
- Apple
	- iOS for mobile devices
	- MacOS for desktop devices
	- Comes preinstalled on Apple devices
	- Cannot be bought separately, only on Apple devices
	- Unix based
	- Very secure very stable
- ChromeOS
	- Only on Chromebooks
	- Built on Chromium OS, which is open source
	- Requires Google Account
	- Cloud based, requires internet
	- Faster boot because doesn't load as much software
	- Popular in schools, affordable and secure
	- Modified version of Chrome browser
- Some Linux Distros
### Open Source
- Anyone can see, use, modify code
- Faster software creation
- Better software management
- Linux
	- Distros
- Android
### Embedded
- Low-cost, low resource operating system
- Single purpose
- Optimized for real time processing
- Cars, medical devices, consumer electronics, gaming consoles
## Text-Based
- CLI Command Line Interface
- Type commands into console
- Manage files, run programs, change settings
- No mouse
- Linux distros
	- Ubuntu (Debian based)
	- Debian
	- Red Hat
	- Mint
- No gui, less resources to run
- Simple efficient
- Scripting
- Common on remote machines
- Faster, more stable, more reliable, so more common on servers
## Visual
- GUI Graphical User Interface
- Most common among consumer products
- Icons, touch screens, mouse
- More natural
- Tablets
	- Icons
	- Touch screens
	- iPad
	- Stylus
- Apple Vision Pro headset
	- Tracks eye and hand movements
	- Looking at icons in field of vision and finger motions
## Operating System Functions
### Drivers and Devices
- Driver - Software that tells OS how to use hardware
- Each piece of hardware has driver
- Plug and Play
	- Basic devices, automatically compatible with OS
	- Mice
	- Keyboards
	- Flash Drives
	- OS's have large libraries of common drivers
- Windows
	- Device Manager
	- Update, disable, uninstall
	- Windows Updates auto update drivers
### Application Management
#### Installing Applications
- OS adds software to list of available software
- Windows
	- Settings > Apps
- Apple
	- Application Dock
	- Applications Folder
- App store
- Download from internet
- OS automatically places applications in proper location
#### Using Applications
- Programs work with file type
- Word opens .doc files
- Multiple programs can open same file type
- Can set default app to open file type, ex .jpg
#### Startup Applications
- OS can automatically start up applications
- Windows Task Manager
- More start up applications, longer boot time
- Regularly disable software start ups
### Task Management
- Windows Task Manager (accessible from Control + Alt + Delete)
- Mac Activity Monitor
- Monitor how computer is performing
- Info on
	- Software
	- Processes
	- Services
	- Individual task compute power
	- Users logged into system
- Handle programs that aren't responding
- Force stop / quit programs
- See programs that automatically start up
- CPU usage meter
- Memory usage
- Disk usage
- Network usage
- Sort processes by metric
- Antivirus consumes a lot of resources, sort to find then stop
- Performance tab
	- Network usage
### System Services
- Programs that run in the background
- No user interaction
- Assist with
	- Signing in
	- Browsing internet (firewall, network services)
	- Antivirus
	- Backup software
- Support import functions
	- Printing
	- OS Updates
	- Bluetooth
- Applications take advantage of services to optimize performance
- Pause, resume, restart through OS
#### Task Scheduler
- Decide when task / services should run
- Windows Task scheduler automatically starts app / runs script based on events
- Run on time (exact date or cadence)
- Common scheduled tasks
	- Backups
	- Malware scans
	- System updates
- Common triggers
	- Date
	- Time
	- Login
	- Sysem events
### File / Disk Management
#### Basics
- File is container of data
- OS decides how to handle files
	- Sorting files into predetermined locations
	- What app to open file
- Files can be local or on external device
- Windows - File Explorer
	- C: Drive - Primary file location
	- New Technology File System (NTFS)
		- Default file system on 64 bit Windows
		- File compression
		- RAID support
		- Encryption
		- Disk quotas
		- Utility for organizing files / folders on storage media
		- Partition
			- Will go C: D: E: etc
- Mac - Finder
	- File system
	- Can also launch apps
- Linux
#### Maintaining HDD
- File data is not stored in sequentially
- Deleted files contain gaps
- When files are created / modified, new information fills gaps
- Files slowly become more fragmented over time
- Slows computer perfomance
- Defragmentation (defrag) - Reordering / consolidating files, improves performance
- Windows - Defragment and Optimize Drives utility
#### Working with Files
- Drive - section of persistent memory to store files
- Folders organize files on a drive
- Can set permissions on files and folders
- OS can separate files depending on user
- File location - filename and filepath
- First folder is root
- Filepath is all folders (separated by \ on Windows) to file from root
- Files have metadata
	- Characteristics / properties files
	- Describe file, file type
#### Compression
- Reduce amount of space file takes up
- File stored in more efficient form
- JPEG
	- Typically smaller than other file types
	- Lossy
- Can be lossless
- Folders can be compressed
	- ZIP file
#### Encryption
- Can automatically encrypt data when saving
- Encrypted files require encryption key to open
- Protects file if
	- device is stolen
	- file is moved to another device
#### Permissions
- File system has Access Control List (ACL) for each object (file or folder)
- ACL determines what users can do
- Permissions
	- Full Control
	- Modify - Read Write Delete
	- Read and Execute
	- List File Contents - View folder contents
	- Read Only
	- Write - Add files / folders
#### Journaling
- Tracking file system changes in a log
- Journal used to recover data in event of power loss / interruption
- Restore file system
#### Limitations
- Set max capacity of file system
- Cap individual file size
- Useful on company devices
#### Hidden Files
- Hide files / folders from viewing by default
#### Naming Rules
- Usually up to 255 chars
- Support Unicode text
- Reserved chars
	- ? * / \ < > : " 
#### File Types
* OS can automatically decide how file types are handled
* Files can have extensions to hint OS
	* **Multimedia files:** These include pictures, videos, and audio files.
	- **Document or text files:** These range from plain text documents to Adobe PDFs to Google Docs, which can be saved online or locally.
	- **Data files:** These include spreadsheets and databases.
	- **Executable files:** These are software programs that run on your computer, like a browser or your favorite game.
	- **Archived files:** These are compressed files, with Zip being the most common type. macOS uses its own dmg files but can also work with Zip files.
	- **Internet files:** These include web pages in .html format, as well as cache and cookies.
- Common file types work across OS's
- File types can be OS specific
- Windows
	- .exe (executables)
- Mac
	- .app (applications)
- Linux
	- .elf (Executable and Linkable Format)
- File extension determines default application to open it
#### Managing Files
- Files must have name to be saved
- Each file has unique name and path
- Folders organize files
- OS has default folders 
- Windows
	- Windows 
		- OS files
		- Don't put files in here
	- Program Files / Program Files (x86)
		- Files for apps
		- Automatically populated
	- Users
		- Documents
		- Music
		- Pictures
#### Copy / Move Files
- Files and folders can be
	- Copy
	- Paste
	- Rename
	- Move
	- Cut
- Mac has no cut command
	- Must copy then delete
#### Deleting Files
- Windows
	- Recycling Bin
- Mac
	- Trash
- Files sit here until actually deleted
- Can be recovered if still inside
- To permanently delete, right click then empty / delete
### Back Ups
- Duplicating files to reduce chance of loss
- Moving is not backing up
- Backing up should involve multiple locations
- Prioritize what user made
	- User document
	- Don't prioritize OS, apps
#### Essentials
- User made files
- App settings / customizations
- Whole computer system
#### System Backup
- Setting up computer system takes time
- Having system backup protects against computer crash
- Complicated
- Involve creating fully bootable disk image
- Do full back up once
- Follow up with incremental backups
- Only save files / changes that have been modified since last backup
- On crash, do full system backup then incremental backups
#### Local Backups
- Backups on a physical storage device (local device)
- Flash Drive
- SD Card
- Not enough space for full backup
- Good for most important files
- Mac
	- Time Machine
- Windows
	- Windows Backup
- External hard drive
	- Space for full system image
	- Acronis
	- Clonezilla
#### Cloud Backups
- Backups using space on a remote device (another device connected through the internet)
- Convenient
- Flexible
- Scalable
- Require network bandwidth, constant reliable internet connection
- Takes longer
- Microsoft
	- OneDrive
	- Accessible through File Explorer
- Apple
	- iCloud
	- Accessible through Finder
- Google
	- GoogleDrive
- Dropbox
- Amazon
#### Back Service Businesses
- Carbonite
- Installed on user computers
- Auto backups
- Businesses view backups as insurance
- Losing data is losing money
- User data is stored on cloud
#### Backup Testing
- Regularly test backups
- Error Detection
	- Problems with backup media or their configuration can cause failure
	- Could cancel entire backup
	- Backup software checks if backup worked and reports errors
- Configuration
	- Make sure all data is there as backup is happening
- Test Restore
	- Test if can successfully backup data
	- Save data to different folder to avoid overwrite


### standard input / output
`	STDIN '0'`
	`STDOUT '1'`
	`STDERR '2'`
	
	Redirect STDOUT:  1>
	Redirect STDERR:  2>
	Redirect STDIN: < or 0<
	Redirect STDERR -> STDIN: 2>&1


* Linux directoires
	/	root
	/dev	devices, disk and all other hardware
	/etc	configuration files
	/home	user home folders
	/usr	user program and libraries
	/var	variables

	
* find aaj i passwd, 
	cat /etc/passwd | grep aaj | cut 'd':' -f 5 | cut -d' ' -f1 | tr 'a-z 'A-Z'



* Find all files with extension .c, feed to cat command and count all lines 
	find . -name '*.c* -exec cat {} \; | wc -l


* Install GNU C Compiler
	sudo dnf install gcc


* Display local firewall settings (
	sudo nft list ruleset


* Follow log actively
	tail -f


* Disk operations
	Prep new disk
		List all disks / devices
		ls -l /dev/sd*
		
		create new partition
		gdisk /dev/sdc
	
		Assign fileformat to new partition
		makexfs /dev/sdc1

		Create home folder for new disk
		mkdir /datadisk

		Assign disk to folder name
		mount /dev/sdc /datadisk



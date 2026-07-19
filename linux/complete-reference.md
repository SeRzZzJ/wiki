# Complete Linux Reference Cheat Sheet

## 1. System Information & Status
* `uname` - Shows the kernel name.
* `uname -a` - Shows all system information, kernel, and architecture.
* `uname -r` - Shows the kernel release version.
* `uname -m` - Shows the machine hardware architecture.
* `uname -o` - Shows the operating system name.
* `lscpu` - Displays detailed CPU hardware specifications.
* `lsblk` - Lists block devices, disks, and partitions.
* `free -h` - Displays memory usage in human-readable format.
* `df -h` - Shows disk space usage by filesystem.
* `uptime` - Shows how long the system has been running and load averages.
* `uptime -p` - Shows system uptime in a short, easy-to-read format.
* `uptime -s` - Shows the exact date and time since the system started.

## 2. User & Environment Management
* `who` - Lists all currently logged-in users.
* `w` - Displays detailed user information and their current activities.
* `whoami` - Prints the username of the current active user.
* `last` - Shows the history of recent user logins.
* `env` - Lists all active environment variables.
* `echo $PATH` - Displays the system executable search path.
* `export PATH=$PATH:/new/path` - Adds a new directory to the system PATH variable.
* `date` - Displays or sets the current system date and time.
* `timedatectl` - Shows time zone configurations.
* `timedatectl set-timezone America/New_York` - Changes the system time zone.

## 3. File & Directory Operations
* `ls` - Lists files and directories in the current folder.
* `ls -l` - Displays files in a detailed long-listing format.
* `ls -la` - Lists all files, including hidden files starting with a dot.
* `ls -lh` - Shows file sizes in human-readable formats (K, M, G).
* `ls -lt` - Sorts the file list by modification time, newest first.
* `cd` - Changes directory to the user's home folder.
* `cd /path/to/dir` - Navigates to a specific directory path.
* `cd ..` - Moves up one directory level.
* `pwd` - Prints the absolute path of the current working directory.
* `mkdir newdir` - Creates a new empty directory.
* `mkdir -p path/to/dir` - Creates nested directories recursively.
* `rmdir dirname` - Removes an empty directory.
* `rm filename` - Deletes a specific file.
* `rm -rf dirname` - Forces the recursive deletion of a directory and its contents.

## 4. File Content & Manipulation
* `cat filename` - Displays the entire contents of a file on the screen.
* `less filename` - Opens a file with interactive pagination controls.
* `head filename` - Shows the first 10 lines of a file.
* `tail filename` - Shows the last 10 lines of a file.
* `tail -f logfile` - Follows and views file updates in real time.
* `cp source.txt dest.txt` - Copies a file to a new destination.
* `cp -r src_dir/ dest_dir/` - Copies a directory and all its contents recursively.
* `cp -p file.txt backup.txt` - Copies a file while keeping its original attributes.
* `mv old.txt new.txt` - Moves or renames files and directories.

## 5. File Searching & Permissions
* `find /path -name "filename"` - Searches for files by name in a specific path.
* `find /path -mtime -7` - Finds files modified within the last 7 days.
* `find /path -type f -name "*.txt"` - Finds only files that match a specific text pattern.
* `locate filename` - Finds files quickly using a pre-built system index.
* `chmod 755 filename` - Sets file permissions using standard numeric values.
* `chmod +x script.sh` - Adds executable permissions to a file.
* `chown user:group filename` - Changes owner and group assignments for a file.
* `chown -R user:group dir/` - Changes owner and group assignments recursively.

## 6. Process Management
* `ps` - Displays processes running in the current terminal session.
* `ps aux` - Shows detailed information for all running system processes.
* `ps -ef --forest` - Displays running processes organized in a visual tree.
* `top` - Monitors active system processes and resource usage in real time.
* `htop` - Provides an interactive, colorized system process viewer.
* `kill 1234` - Terminate a process safely using its Process ID (PID).
* `kill -9 1234` - Forces a process to terminate immediately.
* `killall processname` - Terminates all active processes sharing the same name.
* `jobs` - Lists background jobs tied to the current shell.
* `bg %1` - Resumes a paused background job.
* `fg %1` - Brings a background job to the active foreground.
* `command &` - Runs a specified command directly in the background.
* `nohup command &` - Runs a background command that persists after terminal closure.

## 7. Service & System Logs
* `systemctl status service` - Shows the active status of a system service.
* `systemctl start service` - Starts a stopped system service.
* `systemctl enable service` - Configures a service to start automatically at boot.
* `journalctl -f` - Monitors system log entries in real time.
* `journalctl -u service` - Filters and displays logs for a specific service.
* `dmesg` - Shows kernel ring buffer diagnostic messages.

## 8. Network Operations
* `ip addr show` - Displays all network interfaces and assigned IP addresses.
* `ip route show` - Shows the current system routing table.
* `ip link set eth0 up` - Activates a specific network interface.
* `ifconfig` - Shows network configurations (legacy command).
* `ping google.com` - Tests network connectivity to a remote host.
* `traceroute google.com` - Shows the path packets take to reach a destination.
* `netstat -tuln` - Lists active listening ports and connections.
* `ss -tuln` - Displays listening ports using a fast, modern utility.
* `scp file.txt user@host:/path/` - Copies files securely to a remote host over SSH.
* `rsync -avz src/ user@host:/dest/` - Synchronizes folders efficiently between locations.

## 9. Text Processing & Filters
* `grep "pattern" filename` - Searches for matching text patterns within a file.
* `grep -i "pattern" filename` - Performs a case-insensitive text search.
* `grep -r "pattern" /path/` - Searches for text patterns recursively through a directory.
* `sed 's/old/new/g' filename` - Replaces specified text strings globally inside a file.
* `awk '{print $1, $3}' filename` - Extracts and prints specific data columns from a file.
* `sort filename` - Sorts lines of text alphabetically.
* `uniq filename` - Filters out duplicate lines from a sorted file.
* `wc -l filename` - Counts the total number of lines in a text file.
* `cut -d',' -f1 file.csv` - Extracts a specific data field using a custom delimiter.

## 10. Archive & Compression
* `tar -czf archive.tar.gz files/` - Creates a compressed gzip tar archive.
* `tar -xzf archive.tar.gz` - Extracts the contents of a compressed gzip tar archive.
* `tar -tf archive.tar` - Lists the contents of an archive file without extracting it.
* `gzip filename` - Compresses a single file into a .gz format.
* `zip archive.zip file1 file2` - Creates a standard zip archive file.
* `unzip archive.zip` - Extracts data from a standard zip archive file.
* `du -sh /path/` - Shows the summary of the total size of a directory.

## 11. User & Account Administration
* `useradd -m username` - Adds a new user account and creates their home directory.
* `usermod -aG group username` - Appends a user to an administrative or secondary group.
* `userdel -r username` - Deletes a user account along with their home directory.
* `groupadd groupname` - Creates a new user security group.
* `su - username` - Switches the current terminal session to another user.
* `sudo command` - Executes a target command with administrative root privileges.
* `passwd` - Changes the password for the current active user.
* `chage -l username` - Displays password expiration and aging details for a user.

## 12. Package Management
* `apt update` - Updates the local package index on Debian/Ubuntu systems.
* `apt install packagename` - Installs software packages on Debian/Ubuntu systems.
* `yum install packagename` - Installs software packages on Red Hat/RHEL systems.
* `snap install packagename` - Installs cross-distribution snap application packages.
* `flatpak install packagename` - Installs sandboxed desktop applications.

## 13. Security & Firewalls
* `ufw enable` - Activates the Uncomplicated Firewall utility.
* `ufw allow 22/tcp` - Permits incoming traffic on port 22 (SSH).
* `ufw status verbose` - Displays the current active firewall rules and status.
* `sha256sum filename` - Generates a secure SHA256 checksum to verify file integrity.

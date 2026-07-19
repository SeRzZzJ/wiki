# Network Operations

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


# Bash Scripting

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Getting Started](#getting-started)
   - [Connecting and Elevating Privileges](#connecting-and-elevating-privileges)
   - [Checking Bash Version and Location](#checking-bash-version-and-location)
4. [The Path Environment Variable](#the-path-environment-variable)
5. [Shortcuts](#shortcuts)
   - [Tab Completion](#tab-completion)
   - [Up and Down Arrows](#up-and-down-arrows)
   - [History](#history)
6. [Creating Your First Script](#creating-your-first-script)
7. [A Parsing Script](#a-parsing-script)
8. [Working with /etc/passwd](#working-with-etcpasswd)
9. [Brace Expansion](#brace-expansion)
10. [Loops](#loops)
11. [Basic Input Parameters](#basic-input-parameters)
12. [Deliverables](#deliverables)
13. [Additional Resources](#additional-resources)

## Overview

💡 Scripting is a valuable part of any sysadmin's toolkit. You have been exposed to bash during both your dhcp02 and web01 labs, so this module will focus directly on the use of Bourne Again Shell, either interactively (engages you, the user, for input), or through the use of a script (run and done).

## Prerequisites

You will need the following systems:
- fw02
- ad02
- wks02
- web01

## Getting Started

SSH into your Linux server from wks01 as a named Linux user (as opposed to a domain user), elevate to root, and then determine your bash version and where the actual bash program resides.

> **Note:** Consider downloading PuTTY if you are having formatting issues with ssh in PowerShell.

### Connecting and Elevating Privileges

```bash
# SSH from Windows client
ssh yourusername@web01-daniel

# Elevate to root
su -
# or
sudo -i
```

### Checking Bash Version and Location

```bash
# Check bash version
bash --version

# Find where bash is located
which bash

# Alternative method
whereis bash
```

**Expected Output:**
```
GNU bash, version 4.2.46(2)-release (x86_64-redhat-linux-gnu)
/bin/bash
```

## The Path Environment Variable

The Path Environment Variable is very important. It tells your Bash interpreter which directories to scan for applications that match your command.

### Viewing Environment Variables

To show all Environment Variables:

```bash
env
```

This displays all current environment variables including PATH, HOME, USER, SHELL, etc.

### Checking Your Path as Root

While logged in as root:

```bash
echo $PATH
```

**Example root PATH:**
```
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
```

### Checking Your Path as Regular User

Go back to the normal user with `exit`, and check out your path:

```bash
exit  # Return to normal user
echo $PATH
```

**Example user PATH:**
```
/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/home/daniel/.local/bin:/home/daniel/bin
```

**Question:** What has changed? And where does this change come from?

Your profile information comes from several files in `/etc`, as well as your home directory.

- If you want to modify the path for **all users**, then you would do so in a file in `/etc`
- If you are just changing the **user's specific environment**, then you would do it in configurations located in their home directory

**Reference:** [Bash Startup Files Documentation](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)

The hidden files `.bash_profile` and `.bashrc` are the user specific configuration files in the user's home directory.

> 💡 **Tip:** Unlike Windows, Linux hidden files are those files that have a leading period (`.`). To see these files, enter `ls -la`

### Viewing Hidden Configuration Files

```bash
# List all files including hidden ones
ls -la ~

# View contents of bash configuration files
cat ~/.bash_profile
cat ~/.bashrc

# View system-wide bash configuration
cat /etc/bashrc
cat /etc/profile
```

## Shortcuts

### Tab Completion

From your home directory, navigate to `/usr/share/firewalld/tests/` just using the minimal number of characters and the tab key to complete. Once there, enter `cd -` to go back to the last directory you were in.

**Example:**
```bash
cd ~                    # Start at home directory
cd /u[TAB]              # Completes to /usr/
cd /usr/sh[TAB]         # Completes to /usr/share/
cd /usr/share/fi[TAB]   # Completes to /usr/share/firewalld/
cd /usr/share/firewalld/te[TAB]  # Completes to /usr/share/firewalld/tests/
pwd                     # Verify location
cd -                    # Return to previous directory (home)
pwd                     # Verify you're back home
```

### Up and Down Arrows

Hit the up arrow until you get back to your original cd statement.

### History

Type `history` to see what has gone on before. If you echo the `$HISTSIZE` environment variable, it shows you how many entries are saved.

```bash
history                 # Show command history
echo $HISTSIZE          # Show how many commands are saved (typically 1000)
history | tail -20      # Show last 20 commands
history | grep cd       # Search history for specific commands

# Execute a command from history
!100                    # Run command number 100
!!                      # Run the last command
!ssh                    # Run the most recent ssh command
```

> 💣 **Security Note:** This saved history can be a security vulnerability if clear text passwords or other sensitive material are typed and saved as command line parameters. It is also a juicy artifact of interest for digital forensics professionals.

> **Note:** Things like MySQL, Python, and some other services store some info in `.history` files. It's best to clear them regularly on a production server, or chmod them in a way they are not readable by all users/groups.

### Managing History Files

```bash
# View history file location
echo $HISTFILE          # Usually ~/.bash_history

# Clear current session history
history -c

# Delete history file
rm ~/.bash_history

# Prevent command from being saved (add space before command)
 ls -la                 # Note the leading space

# View other history files
ls -la ~/.*history      # Show all history files
cat ~/.mysql_history    # MySQL command history
cat ~/.python_history   # Python interpreter history
```

## Creating Your First Script

The following shows a simple bash script. Use either nano or vi to author this.

### Creating the Script with Nano

```bash
nano test.sh
```

**Enter the following content:**
```bash
#!/bin/bash
echo "Hello World"
```

**Save and exit:** Press `Ctrl+X`, then `Y`, then `Enter`

### Creating the Script with Vi

```bash
vi test.sh
```

**Enter the following content:**
1. Press `i` to enter insert mode
2. Type:
```bash
#!/bin/bash
echo "Hello World"
```
3. Press `Esc` to exit insert mode
4. Type `:wq` and press `Enter` to save and quit

### Understanding the Shebang Line

The `#!/bin/bash` line is called a "shebang" or "hashbang":
- `#!` tells the system this is an executable script
- `/bin/bash` specifies which interpreter to use
- Must be the very first line of the script

### Running Scripts

You can explicitly invoke bash, and pass your new script as a file parameter:

```bash
bash test.sh
```

Or, the more common thing to do is to change the file permissions to executable for the current user and leverage the shebang line.

> **Note:** In order to execute a file, the file must have the executable flag set. The call to the script must be prepended with `./` in order to execute in the current directory. If there is another test.sh in the path, then it could be invoked with just `test.sh`.

### Example of changing the permissions of a script file:

```bash
# Check current permissions
ls -l test.sh
# Output: -rw-rw-r-- 1 daniel daniel 31 Nov 10 14:30 test.sh

# Add execute permission for user (owner)
chmod u+x test.sh

# Verify permissions changed
ls -l test.sh
# Output: -rwxrw-r-- 1 daniel daniel 31 Nov 10 14:30 test.sh
#           ^
#           Execute permission added

# Now run the script
./test.sh
```

### Understanding chmod

**Permission types:**
- `r` = read (4)
- `w` = write (2)
- `x` = execute (1)

**Permission groups:**
- `u` = user (owner)
- `g` = group
- `o` = others
- `a` = all

**Common chmod examples:**
```bash
chmod u+x script.sh     # Add execute for user
chmod 755 script.sh     # rwxr-xr-x (common for scripts)
chmod 700 script.sh     # rwx------ (only owner can use)
chmod +x script.sh      # Add execute for all users
```

## A Parsing Script

We are going to work with the `/etc/group` and `/etc/passwd` files. We will run through the example using `/etc/group`, and you will extend the example to do similar things with the `/etc/passwd` file.

### Parsing /etc/group

This one line command (i.e. "one-liner") will parse the `/etc/group` file and pluck out the first, third and fourth fields as shown below using awk:

```bash
awk -F: '{print $1,$3,$4}' /etc/group
```

**Explanation:**
- `-F:` sets the field delimiter to colon
- `$1` = group name
- `$3` = group ID (GID)
- `$4` = group members list

**Sample Output:**
```
root 0 
bin 1 
daemon 2
sys 3
adm 4
wheel 10 daniel
docker 993 daniel
```

### Understanding /etc/group Format

Each line in `/etc/group` has 4 fields:
```
groupname:password:GID:user_list
```

Example:
```
wheel:x:10:daniel,admin
```

### Pipelining with |

In many cases, we wish to filter the results of a script or command down using grep. In this case, we only want to show entries with the group "wheel", this should show your sudo users.

```bash
awk -F: '{print $1,$3,$4}' /etc/group | grep wheel
```

**Sample Output:**
```
wheel 10 daniel,admin
```

### Understanding Pipes

The pipe (`|`) takes the output of one command and uses it as input for the next command.

**More Pipeline Examples:**
```bash
# Count number of groups
awk -F: '{print $1}' /etc/group | wc -l

# Sort groups by GID
awk -F: '{print $3,$1}' /etc/group | sort -n

# Find all groups with GID over 1000
awk -F: '{if($3>1000) print $1,$3}' /etc/group

# Show only group names
awk -F: '{print $1}' /etc/group | head -10
```

### Deliverable 1

Provide a screenshot similar to the one described above showing the wheel group filtered output.

---

## Working with /etc/passwd

Take a look at the following documentation:
- [passwd(5) - Linux man page](http://linux.die.net/man/5/passwd)

Your job is to create a similar script to the one that parsed `/etc/group`. We are interested in the name, uid, gid, directory and shell fields.

### Understanding /etc/passwd Structure

Each line in `/etc/passwd` has 7 fields separated by colons:
```
username:password:UID:GID:GECOS:home_directory:shell
```

**Field Breakdown:**
1. **Username** - login name
2. **Password** - `x` means password stored in `/etc/shadow`
3. **UID** - User ID number
4. **GID** - Primary Group ID number
5. **GECOS** - Comment field (full name, phone, etc.)
6. **Home Directory** - User's home directory path
7. **Shell** - User's default shell

### Solution for Deliverable 2

```bash
awk -F: '{print "name:" $1, " uid:" $3, " group_id:" $4, " homedir:" $6, " shell:" $7}' /etc/passwd
```

**Sample Output:**
```
name:root  uid:0  group_id:0  homedir:/root  shell:/bin/bash
name:bin  uid:1  group_id:1  homedir:/bin  shell:/sbin/nologin
name:daemon  uid:2  group_id:2  homedir:/sbin  shell:/sbin/nologin
name:daniel  uid:1001  group_id:1001  homedir:/home/daniel  shell:/bin/bash
name:apache  uid:48  group_id:48  homedir:/usr/share/httpd  shell:/sbin/nologin
```

### Additional Useful Commands

```bash
# Show only regular users (UID >= 1000)
awk -F: '$3>=1000 {print $1,$3}' /etc/passwd

# Count total users
wc -l /etc/passwd

# Find users with bash shell
grep /bin/bash /etc/passwd

# Show users with no login shell
grep nologin /etc/passwd
```

### Deliverable 2

Provide the screenshot running a one liner and its output that you used to produce the similar output above for `/etc/passwd`.

## Brace Expansion

Go ahead and figure out how to install the tree package using yum if you haven't already done so (Similar to how we installed DHCP and Apache on Linux).

```bash
sudo yum install tree -y
```

The following example shows how curly braces `{ }` can be used in common commands to execute multiple commands at the same time.

### Basic Brace Expansion

```bash
# Create multiple directories at once
mkdir -p test/{dir1,dir2,dir3}

# View the directory structure
tree test
```

**Output:**
```
test
├── dir1
├── dir2
└── dir3

3 directories, 0 files
```

### More Brace Expansion Examples

```bash
# Create nested directories
mkdir -p project/{src,bin,docs,tests}

# Create files with different extensions
touch file.{txt,pdf,doc}

# Copy file to multiple locations
cp file.txt backup{1,2,3}.txt

# Create numbered directories
mkdir folder{1..5}

# Create directories with letters
mkdir section{a..e}

# Combine with ranges
mkdir -p year{2020..2025}/month{01..12}

# Remove multiple files
rm file.{txt,pdf,doc}
```

### Sequence Expressions

```bash
# Numeric sequences
echo {1..10}          # 1 2 3 4 5 6 7 8 9 10
echo {01..10}         # 01 02 03 04 05 06 07 08 09 10
echo {10..1}          # 10 9 8 7 6 5 4 3 2 1
echo {1..10..2}       # 1 3 5 7 9 (step by 2)

# Letter sequences
echo {a..z}           # a b c d ... z
echo {A..Z}           # A B C D ... Z
echo {z..a}           # z y x ... a
```

## Loops

### Basic Loop Example

One-liner format:

```bash
for i in {1..10}; do echo $i; done
```

### Convert to a script called loop.sh

```bash
#!/bin/bash
for i in {1..10}
do
    echo $i
done
```

> **Note:** The semicolons in the one liner are replaced by newlines in the script.

Make it executable and run it:

```bash
chmod u+x loop.sh
./loop.sh
```

### Deliverable 3: Ping Sweeper

Convert the script above, using both the echo and possibly the ping command on the following line (1 ping only). Attempt to ping 192.168.4.1-10. Provide a screenshot showing your updated bash script syntax, and its output.

### Creating the Ping Sweeper Script

```bash
nano pingsweep.sh
```

**Basic Version:**
```bash
#!/bin/bash
for i in {1..10}
do
    echo "Pinging 192.168.4.$i"
    ping -c 1 192.168.4.$i
done
```

**Expected Output:**
```
Pinging 192.168.4.1
PING 192.168.4.1 (192.168.4.1) 56(84) bytes of data.
64 bytes from 192.168.4.1: icmp_seq=1 ttl=64 time=0.234 ms
...
Pinging 192.168.4.2
PING 192.168.4.2 (192.168.4.2) 56(84) bytes of data.
From 192.168.4.100 icmp_seq=1 Destination Host Unreachable
...
```

**Challenge - Filter Out Failed Pings:**
```bash
#!/bin/bash
echo "=== Active Hosts on 192.168.4.0/24 ==="
for i in {1..10}
do
    ping -c 1 -W 1 192.168.4.$i > /dev/null 2>&1
    if [ $? -eq 0 ]; then
        echo "192.168.4.$i is UP"
    fi
done
```

**Advanced Version with Better Output:**
```bash
#!/bin/bash
echo "=== Ping Sweep: 192.168.4.1-10 ==="
echo "=================================="
for i in {1..10}
do
    if ping -c 1 -W 1 192.168.4.$i &> /dev/null; then
        echo "[✓] 192.168.4.$i is ALIVE"
    else
        echo "[✗] 192.168.4.$i is DOWN"
    fi
done
echo "=================================="
echo "Ping sweep complete!"
```

**Make it executable and run:**
```bash
chmod u+x pingsweep.sh
./pingsweep.sh
```

### Deliverable 4: DNS Lookup Script

Create an nslookup script (`nslu.sh`) that provides just the DNS names for those systems found. Use your Virtual LAN address space this time 10.0.5.x. Provide a screenshot showing your updated bash script syntax.

**Hint:** [Bash Guide for Beginners - Chapter 8](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_08_02.html)

### Creating the DNS Lookup Script

```bash
nano nslu.sh
```

**Basic Version:**
```bash
#!/bin/bash
echo "=== DNS Lookup for 10.0.5.0/24 ==="
for i in {1..10}
do
    echo "Checking 10.0.5.$i..."
    nslookup 10.0.5.$i
done
```

**Better Version - Show Only DNS Names:**
```bash
#!/bin/bash
echo "=== DNS Names on 10.0.5.0/24 ==="
echo "================================"
for i in {1..255}
do
    # Attempt reverse DNS lookup
    result=$(nslookup 10.0.5.$i 2>/dev/null | grep "name =")
    
    if [ -n "$result" ]; then
        # Extract just the hostname
        hostname=$(echo $result | awk '{print $4}' | sed 's/\.$//')
        echo "10.0.5.$i -> $hostname"
    fi
done
echo "================================"
echo "DNS lookup complete!"
```

**Advanced Version with Error Handling:**
```bash
#!/bin/bash
echo "=== Reverse DNS Lookup Script ==="
echo "Network: 10.0.5.0/24"
echo "=================================="

for i in {1..254}
do
    # Perform reverse DNS lookup
    lookup=$(host 10.0.5.$i 2>/dev/null)
    
    # Check if lookup was successful
    if [ $? -eq 0 ]; then
        # Extract hostname from output
        hostname=$(echo "$lookup" | grep "domain name pointer" | awk '{print $5}' | sed 's/\.$//')
        
        if [ -n "$hostname" ]; then
            printf "%-15s -> %s\n" "10.0.5.$i" "$hostname"
        fi
    fi
done

echo "=================================="
echo "Scan complete!"
```

**Expected Output:**
```
=== Reverse DNS Lookup Script ===
Network: 10.0.5.0/24
==================================
10.0.5.1        -> fw02-daniel.local
10.0.5.2        -> ad02-daniel.local
10.0.5.3        -> wks02-daniel.local
10.0.5.4        -> web01-daniel.local
==================================
Scan complete!
```

**Make it executable and run:**
```bash
chmod u+x nslu.sh
./nslu.sh
```

**Alternative using dig command:**
```bash
#!/bin/bash
for i in {1..254}
do
    dig -x 10.0.5.$i +short | grep -v "^$"
done
```

## Basic Input Parameters

Take a look at the following `params.sh` file. `$1` and `$2` input variables map to the search term and file input to this script.

### Understanding Positional Parameters

```bash
nano params.sh
```

**Basic params.sh:**
```bash
#!/bin/bash
grep $1 $2
```

Example usage:

```bash
chmod u+x params.sh
./params.sh "root" /etc/passwd
./params.sh "wheel" /etc/group
```

### More Complete Parameter Example

```bash
#!/bin/bash
# params.sh - Search script with parameters

# Check if parameters were provided
if [ $# -lt 2 ]; then
    echo "Usage: $0 <search_term> <filename>"
    echo "Example: $0 root /etc/passwd"
    exit 1
fi

# Assign parameters to named variables for clarity
SEARCH_TERM=$1
FILE=$2

echo "Searching for '$SEARCH_TERM' in $FILE..."
echo "=========================================="
grep "$SEARCH_TERM" "$FILE"
```

### Understanding Special Variables

```bash
$0    # Script name
$1    # First argument
$2    # Second argument
$#    # Number of arguments
$@    # All arguments as separate words
$*    # All arguments as a single word
$?    # Exit status of last command
$$    # Process ID of current shell
```

### Example with All Parameters

```bash
#!/bin/bash
# show_params.sh

echo "Script name: $0"
echo "First parameter: $1"
echo "Second parameter: $2"
echo "Number of parameters: $#"
echo "All parameters: $@"
echo "Process ID: $$"
```

**Run it:**
```bash
chmod u+x show_params.sh
./show_params.sh hello world test
```

**Output:**
```
Script name: ./show_params.sh
First parameter: hello
Second parameter: world
Number of parameters: 3
All parameters: hello world test
Process ID: 12345
```

### Deliverable 5

Modify one of your previous scripts to take an input parameter (perhaps a network prefix). Provide a screenshot of both the output and the shell script syntax.

### Solution: Parameterized Ping Sweeper

```bash
nano pingsweep_param.sh
```

**Script with Network Parameter:**
```bash
#!/bin/bash
# pingsweep_param.sh - Ping sweep with network parameter

# Check if network prefix was provided
if [ $# -eq 0 ]; then
    echo "Usage: $0 <network_prefix>"
    echo "Example: $0 192.168.4"
    exit 1
fi

NETWORK=$1

echo "=== Ping Sweep for $NETWORK.0/24 ==="
echo "====================================="

for i in {1..10}
do
    if ping -c 1 -W 1 $NETWORK.$i &> /dev/null; then
        echo "[✓] $NETWORK.$i is UP"
    else
        echo "[✗] $NETWORK.$i is DOWN"
    fi
done

echo "====================================="
echo "Scan complete!"
```

**Make executable and run:**
```bash
chmod u+x pingsweep_param.sh
./pingsweep_param.sh 192.168.4
./pingsweep_param.sh 10.0.5
```

### Alternative: Parameterized DNS Lookup

```bash
#!/bin/bash
# nslu_param.sh - DNS lookup with network parameter

if [ -z "$1" ]; then
    echo "Usage: $0 <network_prefix>"
    echo "Example: $0 10.0.5"
    exit 1
fi

NETWORK=$1

echo "=== DNS Lookup for $NETWORK.0/24 ==="
echo "====================================="

for i in {1..254}
do
    result=$(host $NETWORK.$i 2>/dev/null | grep "domain name pointer")
    
    if [ -n "$result" ]; then
        hostname=$(echo "$result" | awk '{print $5}' | sed 's/\.$//')
        printf "%-15s -> %s\n" "$NETWORK.$i" "$hostname"
    fi
done

echo "====================================="
```

**Run it:**
```bash
chmod u+x nslu_param.sh
./nslu_param.sh 10.0.5
```

### Deliverable 6: Nmap Scanner Script

Install nmap and create a bash script that will:
1. Ask for user input on nmap parameters (hint: look up command switches for nmap parameters)
2. Execute those parameters after nmap is installed
3. Run an nmap quick scan against your 10.0.5.0/24 network

Provide a screenshot of your script output, as well as the script syntax.

### Installing Nmap

```bash
sudo yum install nmap -y
```

### Creating the Interactive Nmap Script

```bash
nano nmap_scan.sh
```

**Basic Interactive Version:**
```bash
#!/bin/bash
echo "=== Nmap Interactive Scanner ==="
echo "Enter nmap parameters (e.g., -sn, -sV, -O):"
read params

echo "Enter target network (e.g., 10.0.5.0/24):"
read target

echo ""
echo "Running: nmap $params $target"
echo "================================"
nmap $params $target
```

**Advanced Version with Options:**
```bash
#!/bin/bash
# nmap_scan.sh - Interactive nmap scanner

echo "╔════════════════════════════════════╗"
echo "║   Interactive Nmap Scanner         ║"
echo "╚════════════════════════════════════╝"
echo ""

# Display common scan options
echo "Common Nmap Scan Types:"
echo "  -sn    : Ping scan (no port scan)"
echo "  -sS    : SYN stealth scan"
echo "  -sV    : Service version detection"
echo "  -O     : OS detection"
echo "  -A     : Aggressive scan (OS, version, scripts, traceroute)"
echo "  -T4    : Timing template (faster)"
echo "  -p-    : Scan all ports"
echo "  -Pn    : Skip host discovery"
echo ""

# Get scan type from user
echo -n "Enter nmap parameters (or press Enter for quick scan -T4 -F): "
read params

# Use default if nothing entered
if [ -z "$params" ]; then
    params="-T4 -F"
    echo "Using default quick scan: $params"
fi

# Get target from user
echo -n "Enter target network [default: 10.0.5.0/24]: "
read target

# Use default if nothing entered
if [ -z "$target" ]; then
    target="10.0.5.0/24"
    echo "Using default target: $target"
fi

echo ""
echo "════════════════════════════════════"
echo "Executing: nmap $params $target"
echo "════════════════════════════════════"
echo ""

# Run the scan
nmap $params $target

echo ""
echo "════════════════════════════════════"
echo "Scan complete!"
```

**Version with Menu Selection:**
```bash
#!/bin/bash
# nmap_menu.sh - Nmap scanner with menu

echo "╔════════════════════════════════════╗"
echo "║      Nmap Scanner Menu             ║"
echo "╚════════════════════════════════════╝"
echo ""
echo "Select scan type:"
echo "  1) Quick scan (-T4 -F)"
echo "  2) Ping sweep (-sn)"
echo "  3) Service detection (-sV)"
echo "  4) OS detection (-O)"
echo "  5) Aggressive scan (-A)"
echo "  6) Custom parameters"
echo ""
echo -n "Enter choice [1-6]: "
read choice

case $choice in
    1) params="-T4 -F" ;;
    2) params="-sn" ;;
    3) params="-sV" ;;
    4) params="-O" ;;
    5) params="-A" ;;
    6)
        echo -n "Enter custom nmap parameters: "
        read params
        ;;
    *)
        echo "Invalid choice. Using quick scan."
        params="-T4 -F"
        ;;
esac

echo -n "Enter target network [10.0.5.0/24]: "
read target

if [ -z "$target" ]; then
    target="10.0.5.0/24"
fi

echo ""
echo "Running: sudo nmap $params $target"
echo "════════════════════════════════════"
sudo nmap $params $target
```

**Make executable and run:**
```bash
chmod u+x nmap_scan.sh
./nmap_scan.sh
```

### Example Quick Scan Command

```bash
# Quick scan of your network
sudo nmap -T4 -F 10.0.5.0/24

# Ping sweep to find live hosts
sudo nmap -sn 10.0.5.0/24

# Service version detection
sudo nmap -sV 10.0.5.1-10
```

**Expected Output:**
```
Starting Nmap 7.70 ( https://nmap.org )
Nmap scan report for fw02-daniel.local (10.0.5.1)
Host is up (0.00023s latency).
Not shown: 96 filtered ports
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https

Nmap scan report for ad02-daniel.local (10.0.5.2)
Host is up (0.00031s latency).
...

Nmap done: 256 IP addresses (4 hosts up) scanned in 15.32 seconds
```

---

## Quick Reference

### Common Bash Commands

| Command | Description | Example |
|---------|-------------|---------|
| `ls` | List directory contents | `ls -la` |
| `cd` | Change directory | `cd /etc` |
| `pwd` | Print working directory | `pwd` |
| `cat` | Display file contents | `cat file.txt` |
| `grep` | Search text patterns | `grep "error" log.txt` |
| `awk` | Text processing | `awk -F: '{print $1}' /etc/passwd` |
| `sed` | Stream editor | `sed 's/old/new/g' file.txt` |
| `chmod` | Change permissions | `chmod u+x script.sh` |
| `echo` | Print text | `echo "Hello World"` |
| `history` | Show command history | `history \| tail -20` |

### File Permissions

| Symbol | Permission | Numeric |
|--------|------------|---------|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | No permission | 0 |

**Common Permission Sets:**
- `755` = `rwxr-xr-x` (owner can do everything, others can read/execute)
- `644` = `rw-r--r--` (owner can read/write, others can read)
- `700` = `rwx------` (only owner can do anything)
- `777` = `rwxrwxrwx` (everyone can do everything - DANGEROUS!)

### Special Variables

| Variable | Description |
|----------|-------------|
| `$0` | Script name |
| `$1-$9` | Positional parameters |
| `$#` | Number of parameters |
| `$@` | All parameters (separate) |
| `$*` | All parameters (single string) |
| `$?` | Exit status of last command |
| `$$` | Current process ID |
| `$!` | Process ID of last background command |
| `$HOME` | Home directory path |
| `$PATH` | Executable search path |
| `$USER` | Current username |

### Redirection and Pipes

| Operator | Description | Example |
|----------|-------------|---------|
| `>` | Redirect output (overwrite) | `echo "text" > file.txt` |
| `>>` | Redirect output (append) | `echo "text" >> file.txt` |
| `<` | Redirect input | `sort < file.txt` |
| `\|` | Pipe output to next command | `cat file \| grep "pattern"` |
| `2>` | Redirect stderr | `command 2> error.log` |
| `&>` | Redirect both stdout and stderr | `command &> output.log` |
| `/dev/null` | Discard output | `command > /dev/null` |

### Conditional Operators

| Operator | Description |
|----------|-------------|
| `-f file` | File exists and is regular file |
| `-d dir` | Directory exists |
| `-r file` | File is readable |
| `-w file` | File is writable |
| `-x file` | File is executable |
| `-z string` | String is empty |
| `-n string` | String is not empty |
| `$a -eq $b` | Numbers are equal |
| `$a -ne $b` | Numbers are not equal |
| `$a -lt $b` | a is less than b |
| `$a -gt $b` | a is greater than b |

### Loop Examples

**For loop:**
```bash
for i in {1..10}; do
    echo $i
done
```

**While loop:**
```bash
while [ condition ]; do
    # commands
done
```

**Until loop:**
```bash
until [ condition ]; do
    # commands
done
```

---

## Additional Resources

### Official Documentation
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/index.html)

### Tutorials and Guides
- [Bash Guide for Beginners](http://tldp.org/LDP/Bash-Beginners-Guide/html/)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)
- [Bash Scripting Tutorial](https://ryanstutorials.net/bash-scripting-tutorial/)

### Quick References
- [Bash Cheat Sheet](https://devhints.io/bash)
- [Command Line Cheat Sheet](https://www.git-tower.com/blog/command-line-cheat-sheet/)

### Tools Documentation
- [AWK Manual](https://www.gnu.org/software/gawk/manual/)
- [Grep Manual](https://www.gnu.org/software/grep/manual/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)

### Practice and Learning
- [Bash Academy](https://guide.bash.academy/)
- [Linux Journey - Command Line](https://linuxjourney.com/lesson/the-shell)
- [Overthewire Bandit](https://overthewire.org/wargames/bandit/) - Bash command challenges

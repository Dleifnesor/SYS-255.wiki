
## Getting Started

SSH into your Linux server from wks01 as a named Linux user (as opposed to a domain user), elevate to root, and then determine your bash version and where the actual bash program resides.

> **Note:** Consider downloading PuTTY if you are having formatting issues with ssh in PowerShell.

### Checking Bash Version

```bash
bash --version
which bash
```

## The Path Environment Variable

The Path Environment Variable is very important. It tells your Bash interpreter which directories to scan for applications that match your command.

### Viewing Environment Variables

To show all Environment Variables:

```bash
env
```

### Checking Your Path

Go back to the normal user with `exit`, and check out your path:

```bash
echo $PATH
```

**Question:** What has changed? And where does this change come from?

Your profile information comes from several files in `/etc`, as well as your home directory.

- If you want to modify the path for **all users**, then you would do so in a file in `/etc`
- If you are just changing the **user's specific environment**, then you would do it in configurations located in their home directory

**Reference:** [Bash Startup Files Documentation](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)

The hidden files `.bash_profile` and `.bashrc` are the user specific configuration files in the user's home directory.

> 💡 **Tip:** Unlike Windows, Linux hidden files are those files that have a leading period (`.`). To see these files, enter `ls -la`

## Shortcuts

### Tab Completion

From your home directory, navigate to `/usr/share/firewalld/tests/` just using the minimal number of characters and the tab key to complete. Once there, enter `cd -` to go back to the last directory you were in.

### Up and Down Arrows

Hit the up arrow until you get back to your original cd statement.

### History

Type `history` to see what has gone on before. If you echo the `$HISTSIZE` environment variable, it shows you how many entries are saved.

```bash
history
echo $HISTSIZE
```

> 💣 **Security Note:** This saved history can be a security vulnerability if clear text passwords or other sensitive material are typed and saved as command line parameters. It is also a juicy artifact of interest for digital forensics professionals.

> **Note:** Things like MySQL, Python, and some other services store some info in `.history` files. It's best to clear them regularly on a production server, or chmod them in a way they are not readable by all users/groups.

## Creating Your First Script

The following shows a simple bash script. Use either nano or vi to author this.

```bash
#!/bin/bash
echo "Hello World"
```

### Running Scripts

You can explicitly invoke bash, and pass your new script as a file parameter:

```bash
bash test.sh
```

Or, the more common thing to do is to change the file permissions to executable for the current user and leverage the shebang line.

> **Note:** In order to execute a file, the file must have the executable flag set. The call to the script must be prepended with `./` in order to execute in the current directory. If there is another test.sh in the path, then it could be invoked with just `test.sh`.

### Example of changing the permissions of a script file:

```bash
chmod u+x test.sh
./test.sh
```

## A Parsing Script

We are going to work with the `/etc/group` and `/etc/passwd` files. We will run through the example using `/etc/group`, and you will extend the example to do similar things with the `/etc/passwd` file.

### Parsing /etc/group

This one line command (i.e. "one-liner") will parse the `/etc/group` file and pluck out the first, third and fourth fields as shown below using awk:

```bash
awk -F: '{print $1,$3,$4}' /etc/group
```

### Pipelining with |

In many cases, we wish to filter the results of a script or command down using grep. In this case, we only want to show entries with the group "wheel", this should show your sudo users.

```bash
awk -F: '{print $1,$3,$4}' /etc/group | grep wheel
```

### Deliverable 1

Provide a screenshot similar to the one described above showing the wheel group filtered output.

---

## Working with /etc/passwd

Take a look at the following documentation:
- [passwd(5) - Linux man page](http://linux.die.net/man/5/passwd)

Your job is to create a similar script to the one that parsed `/etc/group`. We are interested in the name, uid, gid, directory and shell fields. Your output should look similar to parsing the group file.

### Deliverable 2

Provide the screenshot running a one liner and its output that you used to produce the similar output above for `/etc/passwd`.

## Brace Expansion

Go ahead and figure out how to install the tree package using yum if you haven't already done so (Similar to how we installed DHCP and Apache on Linux).

```bash
sudo yum install tree
```

The following example shows how curly braces `{ }` can be used in common commands to execute multiple commands at the same time.

```bash
mkdir -p test/{dir1,dir2,dir3}
tree test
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

**Expected output format:**
```
Pinging 192.168.4.1
Pinging 192.168.4.2
...
```

**Challenge:** Filter out the failed pings.

### Deliverable 4: DNS Lookup Script

Create an nslookup script (`nslu.sh`) that provides just the DNS names for those systems found. Use your Virtual LAN address space this time 10.0.5.x. Provide a screenshot showing your updated bash script syntax.

**Hint:** [Bash Guide for Beginners - Chapter 8](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_08_02.html)

## Basic Input Parameters

Take a look at the following `params.sh` file. `$1` and `$2` input variables map to the search term and file input to this script.

```bash
#!/bin/bash
grep $1 $2
```

Example usage:

```bash
./params.sh "searchterm" /etc/passwd
```

### Deliverable 5

Modify one of your previous scripts to take an input parameter (perhaps a network prefix). Provide a screenshot of both the output and the shell script syntax.

### Deliverable 6: Nmap Scanner Script

Install nmap and create a bash script that will:
1. Ask for user input on nmap parameters (hint: look up command switches for nmap parameters)
2. Execute those parameters after nmap is installed
3. Run an nmap quick scan against your 10.0.5.0/24 network

Provide a screenshot of your script output, as well as the script syntax.

```bash
sudo yum install nmap
```

Example script structure:

```bash
#!/bin/bash
echo "Enter nmap parameters:"
read params
nmap $params 10.0.5.0/24
```

---

## Additional Resources

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [Bash Guide for Beginners](http://tldp.org/LDP/Bash-Beginners-Guide/html/)
- [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/)

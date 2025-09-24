## Step 1: Create Users and Groups

### Create the groups first
```bash
# As root or with sudo
groupadd Marketing
groupadd Management
```

<img width="450" height="106" alt="image" src="https://github.com/user-attachments/assets/7254ddf7-a49f-4ced-a708-a766fb690904" />


### Create users and assign to groups
```bash
# Create users
useradd Alice
useradd Bob
useradd Charlie

<img width="461" height="65" alt="image" src="https://github.com/user-attachments/assets/79aed628-4471-4154-a247-b52ad69ff56c" />

# Set passwords (you'll be prompted to enter passwords)
passwd Alice
passwd Bob
passwd Charlie

# Add users to groups
usermod -a -G Management Alice
usermod -a -G Marketing Bob
usermod -a -G Marketing Charlie
```

### Verify group memberships
```bash
groups Alice
groups Bob
groups Charlie
```

<img width="559" height="110" alt="image" src="https://github.com/user-attachments/assets/a231485e-8462-41a7-a3f4-40bcab450d98" />

## Step 2: Create Directory Structure

### Create the main directories
```bash
# Create directories in root filesystem
mkdir /marketing
mkdir /management

# Set initial ownership
chown root:Marketing /marketing
chown root:Management /management
```

## Step 3: Set Directory Permissions

### Marketing directory permissions
```bash
# Set permissions so only Marketing group can access
chmod 750 /marketing
# This gives: owner(root)=rwx, group(Marketing)=r-x, others=---
```

### Management directory permissions
```bash
# Set permissions so only Management group can access
chmod 750 /management
 # This gives: owner(root)=rwx, group(Management)=r-x, others=---
```

## Step 4: Create and Configure Files

### Create newproducts.txt for Marketing
```bash
# Create the file
touch /marketing/newproducts.txt

# Set ownership - assuming Fred is the owner who can modify
# Note: The requirements mention Fred but Fred wasn't created as a user
# You may need to create Fred or interpret this as root ownership
chown root:Marketing /marketing/newproducts.txt

# Set permissions: owner can read/write, group can read, others no access
chmod 640 /marketing/newproducts.txt
```

### Create bobreview.txt for Management
```bash
# Create the file
touch /management/bobreview.txt

# Set ownership to Alice and Management group
chown Alice:Management /management/bobreview.txt

# Set permissions: only Alice can modify, Management group can read
chmod 640 /management/bobreview.txt
```

## Step 5: Verification Commands

Run these commands to verify your setup:

```bash
# Check directory permissions and ownership
ls -ld /marketing
ls -l /marketing
ls -ld /management
ls -l /management

# Verify group memberships
getent group Marketing
getent group Management
```

## Understanding Permission Numbers

### Directory Permissions (750):
- **7** (owner): read(4) + write(2) + execute(1) = full access
- **5** (group): read(4) + execute(1) = can access and list directory
- **0** (others): no permissions

### File Permissions (640):
- **6** (owner): read(4) + write(2) = can read and modify
- **4** (group): read(4) = can read only
- **0** (others): no permissions

## Permission Letters Explained

### For Directories:
- **r (read)**: Can list directory contents
- **w (write)**: Can create/delete files in directory
- **x (execute)**: Can access/enter the directory

### For Files:
- **r (read)**: Can view file contents
- **w (write)**: Can modify file contents
- **x (execute)**: Can run file as program

## Troubleshooting Notes

1. **If Fred user doesn't exist**: You may need to create the Fred user or interpret the requirement as root ownership
2. **Permission denied errors**: Ensure you're running commands as root or with sudo
3. **Group membership not taking effect**: Users may need to log out and back in for group changes to take effect

## Expected Results

After completing these steps:
- `/marketing` directory accessible only to Marketing group members
- `newproducts.txt` readable by Marketing group, modifiable by owner (Fred/root)
- `/management` directory accessible only to Management group members
- `bobreview.txt` readable by Management group, modifiable only by Alice

## Security Best Practices

1. Use the principle of least privilege
2. Regularly audit file permissions
3. Use groups for easier permission management
4. Set umask appropriately for default permissions
5. Monitor sensitive directories with tools like auditd
# SSH Remote Server Setup
#Project Url
https://roadmap.sh/projects/ssh-remote-server-setup
## Project Overview

Set up a remote Ubuntu Linux server on AWS EC2 and configured SSH authentication using two different SSH key pairs.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- SSH
- Windows CMD
- Git and GitHub

## Implementation Steps

### 1. Remote Linux Server Setup
- Created an Ubuntu EC2 instance on AWS.
- Configured the security group to allow SSH traffic on port 22.
- Connected to the remote Ubuntu server using the initial AWS key pair.

### 2. SSH Key Generation
Generated two separate Ed25519 SSH key pairs on the local Windows machine.

```bash
ssh-keygen -t ed25519 -C "linux-key-1"
ssh-keygen -t ed25519 -C "linux-key-2"
```

### 3. SSH Server Configuration
- Added both public keys to the Ubuntu server's `~/.ssh/authorized_keys` file.
- Configured SSH directory permissions.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### 4. SSH Authentication Testing

Successfully connected to the Ubuntu server using both private keys.

```bash
ssh -i ~/.ssh/linux-key-1 ubuntu@SERVER_IP
ssh -i ~/.ssh/linux-key-2 ubuntu@SERVER_IP
```

### 5. SSH Client Configuration

Configured the local Windows SSH config file at `C:\Users\Nancy\.ssh\config` with two aliases:

- `linux-server`
- `linux-server-2`

Connected using:

```bash
ssh linux-server
ssh linux-server-2
```

### 6. Project Outcome

- Successfully launched a remote Ubuntu Linux server on AWS EC2.
- Generated two separate SSH key pairs.
- Configured both public keys on the remote server.
- Verified authentication using both private keys.
- Configured SSH aliases for simplified remote access.

## Security

- Private keys were stored locally and not uploaded to GitHub.
- SSH access was restricted using AWS security group rules.

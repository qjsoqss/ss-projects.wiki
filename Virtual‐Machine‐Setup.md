# Virtual Machine Setup

## Network Configuration

The system in current configuration uses 3 VMs. Each VM is configured with:
- A unique hostname (vm1, vm2, vm3, etc.)
- DNS configuration pointing to a common DNS server
- SSH key-based authentication for secure communication

## Initial Setup

The `runner.sh` script handles the initial VM setup:

1. Sets the DNS server
2. Registers the VM in the DNS server
3. Configures SFTP user accounts
4. Sets up SSH keys
5. Installs required packages to run rkhunter
6. Configures cron jobs for scheduled tasks

## Directory Structure

Key directories:
- `/srv/sftpuser/data`: Storage for log files
- `/home/vagrant`: Location for automation scripts
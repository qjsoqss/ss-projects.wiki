# Scripts

## Overview

The system includes several scripts for automation and maintenance tasks.

## runner.sh

This script handles the initial VM setup:
- Configures DNS settings
- Registers the VM with the DNS server
- Sets up SFTP user and directories
- Configures SSH keys
- Sets up cron jobs
- Installs required packages

## archivator.sh

This script manages log file archiving it runs daily at midnight:

- Target directory: `/srv/sftpuser/data`
- Archives stored as ZIP files
- Archives rotated when they exceed 500MB
- Maintains up to 3 archive generations:
  - `logs_arch.zip` (current)
  - `logs_arch_old.zip` (previous)
  - `logs_arch_old_1.zip` (oldest)
- Automatically cleans up source files after archiving

## scheduler.sh

This script runs periodically (every 5 minutes) via cron to:
- Create log entries on other VMs in the network
- Connect to each VM (except itself) via SSH as the sftpuser
- Create or append to log files with the format log_by_<sender>_<date>.log
- Include timestamp information in each log entry

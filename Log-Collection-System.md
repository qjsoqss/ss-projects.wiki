# Log Collection System

## Overview

The log collection system scans virtual machines for log files, extracts relevant information, and stores it in a MongoDB database.

## Log Format

Logs follow a specific naming convention:
- `log_by_<sender>_<date>.txt`

Each log entry contains:
- Sender VM hostname
- Timestamp


## Collection Process

The `logs_manager.py` script handles the log collection process:

1. Connects to each VM using SSH
2. Checks for log archives (`~/logs_arch.zip`) and extracts them to `/tmp/unzipped_logs` if present
3. Searches for log files in the following directories:
   - `/srv/sftpuser/data` (primary log storage)
   - `/tmp/unzipped_logs` (extracted archive logs)
4. Parses each log file to extract:
   - Sender VM
   - Date
   - Timestamps
   - Receiver VM
5. Organizes data by date, receiver, and sender
6. Inserts or updates records in MongoDB

## MongoDB Schema

The MongoDB database uses the following schema:
- Database: `logs_db`
- Collection: `logs`
- Document structure:
  ```json
  {
    "date": "YYYY-MM-DD",
    "vms": {
      "receiver_vm": {
        "sender_vm": ["timestamp1", "timestamp2", ...]
      }
    }
  }
# Docker Environment

## Overview

The system is containerized using Docker and Docker Compose.

## Components

The docker-compose.yaml file defines two main services:

### MongoDB Service
- Image: `mongo:6.0`
- Container name: `mongo_logs`
- Port: 27017
- Environment variables:
  - Root username and password for authentication
- Persistent volume for data storage

### Scanner Service
- Image: `artamonovdima/python_scanner:vol2`
- Container name: `python_scanner`
- Port: 5000 (web interface)
- Environment variables:
  - DNS server IP
  - MongoDB connection URI
  - Number of VMs to scan
  - Path to SSH private key
- Mounts the SSH key as a read-only volume
- Depends on the MongoDB service


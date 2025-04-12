
# Web-Interface

## Overview

The web interface provides a user-friendly way to view and analyze log data collected from the VMs. It's built using Flask and Bootstrap.

## Features

- View logs aggregated by machine
- Filter logs by date
- Sort logs in ascending or descending order
- Paginate through large result sets
- Manually refresh log data from VMs

## Routes

| Route | Description |
|-------|-------------|
| `/` | Home page - redirects to report view |
| `/report` | Displays a summary of records per machine |
| `/logs_by_day` | Shows detailed logs grouped by day, receiver, and sender (accepts request param 'sort') |
| `/refresh` | Triggers a new scan of VMs for log data |

## Views

### Machine Records Report
Shows a summary table with:
- Machine name
- IP address
- Total record count
- Pagination controls

### Logs by Day
Shows a hierarchical view of logs:
- Grouped by date
- Then by receiver VM
- Then by sender VM
- Expandable timestamp details
- Date filter and sort controls

## Templates

The interface uses two main templates:
- `base.html`: Provides the common layout, navigation, and styling
- `report.html`: Contains the specific report views and filters
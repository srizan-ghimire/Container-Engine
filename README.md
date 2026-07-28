# Container-Engine

A custom Linux container runtime implementation built in Go.

This project uses Linux kernel features—such as namespaces, cgroups (control groups), and chroot/pivot_root—to isolate and manage lightweight container processes.

## Features

- Process Isolation: Uses Linux namespaces (PID, UTS, Mount) to isolate system resources.
- Resource Limits: Uses Linux cgroups to limit CPU and memory usage.
- Filesystem Isolation: Restricts processes to a custom root filesystem.

## Prerequisites

- Operating System: Linux (or Linux VM / WSL2)
- Go: Version 1.20 or higher
- Privileges: Root/sudo access (required for managing namespaces and cgroups)

## Setup and Usage

1. Clone the repository:
   git clone https://github.com/srizan-ghimire/Container-Engine.git
   cd Container-Engine

2. Build the executable:
   go build -o container-engine main.go

3. Run a process inside a container:
   sudo ./container-engine run /bin/bash

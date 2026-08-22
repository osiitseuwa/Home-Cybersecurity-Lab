# Host Hardware

## Overview

The cybersecurity lab is hosted on an HP EliteBook 840 G6 running Windows 11 Pro. The system provides the physical computing resources used by VMware Workstation to operate the virtual lab environment.

## Host Specifications

| Component               | Specification                  |
| ----------------------- | ------------------------------ |
| System                  | HP EliteBook 840 G6            |
| Host Operating System   | Windows 11 Pro                 |
| Processor               | Intel Core i5-8365U @ 1.60 GHz |
| Architecture            | x64                            |
| Memory                  | 16 GB RAM                      |
| Primary Storage         | 237 GB                         |
| File System             | NTFS                           |
| Virtualization          | Enabled                        |
| Virtualization Platform | VMware Workstation             |

## Resource Considerations

The host has 16 GB of physical memory. Because the host operating system and virtual machines share these resources, virtual machine memory and processor allocations must be managed carefully when multiple systems are running simultaneously.

Storage capacity is also a constraint in the current environment. Approximately 10 GB of free space was available during the initial documentation of the lab. Existing virtual machines will therefore be used where possible, and unnecessary virtual machine snapshots, duplicate installation media, and additional large virtual machines will be avoided.

Additional storage would improve the lab's ability to maintain multiple snapshots and expand the environment in the future.

## Virtualization Support

Hardware virtualization is enabled on the host system and VMware Workstation is successfully running the lab virtual machines.

Windows virtualization-based security is also active on the host.

## Security and Privacy Considerations

Detailed system information was collected using Windows system administration commands. Only information relevant to understanding the lab environment is included in this repository.

Host-specific information such as the Windows Product ID, local hostname, logon information, and unnecessary network identifiers has intentionally been excluded from the public documentation.

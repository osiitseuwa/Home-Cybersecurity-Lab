# Lab Overview

## Project Purpose

The Home Cybersecurity Lab is a virtualized environment designed to provide a safe and controlled space for developing practical cybersecurity, networking, system administration, and security testing skills.

The lab allows security tools and techniques to be practiced against systems that I own and control without affecting production systems or unauthorized devices.

## Lab Environment

The lab is hosted on a Windows 11 laptop using VMware Workstation as the virtualization platform.

The current environment consists of three virtual machines:

| Virtual Machine | Role | IPv4 Address |
| --- | --- | --- |
| Kali Linux | Security testing workstation | 192.168.112.129 |
| Metasploitable 2 | Intentionally vulnerable target system | 192.168.112.130 |
| Windows 11 | Windows lab and target system | 192.168.112.131 |

All three virtual machines are currently assigned addresses within the `192.168.112.0/24` subnet.

The VMware network configuration will be verified and documented separately before making assumptions about the network mode being used.

## System Roles

### Kali Linux

Kali Linux serves as the primary security testing workstation in the lab.

It provides access to cybersecurity and networking tools that will be used throughout future portfolio projects for activities such as network discovery, vulnerability assessment, packet analysis, and authorized security testing.

### Metasploitable 2

Metasploitable 2 is an intentionally vulnerable Linux virtual machine designed for cybersecurity training.

It provides a controlled target that can be used to safely practice vulnerability identification and security testing techniques.

### Windows 11

The Windows 11 virtual machine provides a Windows-based environment for practicing system administration, networking, security configuration, monitoring, and future security testing.

## Lab Safety

All security testing performed in this project will be limited to systems that are part of my personal lab environment.

Intentionally vulnerable systems such as Metasploitable 2 will only be used within the controlled VMware environment.

Testing will not be performed against systems, networks, or services without authorization.

## Current Status

At the beginning of this project:

- VMware Workstation is installed and operational.
- Hardware virtualization is enabled on the Windows 11 host.
- Kali Linux boots successfully.
- Metasploitable 2 boots successfully.
- Windows 11 VM boots successfully.
- All three virtual machines have functioning network interfaces.
- The three virtual machines currently have IPv4 addresses within the same `/24` subnet.

Further configuration, validation, documentation, and testing will be completed throughout this project.
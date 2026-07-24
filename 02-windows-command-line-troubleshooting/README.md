# Windows Command-Line System and Network Troubleshooting

## Overview

In this lab, I practiced Windows command-line tools that can help a support technician collect system information, troubleshoot network issues, inspect active connections, investigate processes, and check system health.

I started from a Linux TryHackMe AttackBox and used SSH to connect to a Windows Server 2022 machine. After the connection was established, the commands shown below were executed in the Windows **Command Prompt (`cmd.exe`)**, not in Linux and not in PowerShell. SSH was only the remote-access method.

## Objectives

- Identify the Windows version and system configuration
- Inspect IP, gateway, DHCP, DNS, and MAC address information
- Test connectivity, route visibility, and DNS resolution
- Review active network connections and listening services
- Find and filter running processes
- Understand how a process can be ended safely
- Check disk, driver, and protected system-file health
- Interpret results instead of relying on a single test

## Lab Environment

| Component | Details |
| --- | --- |
| Training platform | TryHackMe |
| Starting system | Linux AttackBox |
| Target system | Windows Server 2022 Datacenter |
| Remote access | SSH from Linux to the Windows server |
| Windows shell | Command Prompt (`cmd.exe`) |
| File system | NTFS |

## 1. Environment and System Information

### `set`

The `set` command displays environment variables. These can help identify the signed-in user, computer name, home directory, temporary directory, command path, processor architecture, and other session details.

![Environment variables displayed with set](screenshots/01-set-environment-variables.png)

Helpdesk use: confirm which user profile and environment the application is running under and inspect values such as `PATH`, `TEMP`, `USERNAME`, and `USERPROFILE`.

### `ver`

The `ver` command quickly displays the Windows version and build.

![Windows version displayed with ver](screenshots/02-ver-windows-version.png)

Helpdesk use: check whether an operating-system version or build may affect software compatibility, updates, or known issues.

### `systeminfo`

`systeminfo` provides a larger system summary, including the hostname, operating system, build, architecture, memory, boot time, hotfixes, network adapters, and domain or workgroup.

![System details displayed with systeminfo](screenshots/03-systeminfo-system-details.png)

Important observations from this lab:

- Hostname: `WINSRV2022-CORE`
- Operating system: Windows Server 2022 Datacenter
- Architecture: x64-based PC
- System type: Amazon EC2 virtual machine
- Membership: `WORKGROUP`, not a domain
- DHCP: enabled

Helpdesk use: collect a baseline before installing software, investigating performance, checking update status, or escalating a device issue.

## 2. Network Configuration

### `ipconfig`

`ipconfig` displays the main TCP/IP configuration for each network adapter.

![Basic network configuration displayed with ipconfig](screenshots/04-ipconfig-basic.png)

The output showed:

- IPv4 address: `10.67.184.17`
- Subnet mask: `255.255.192.0`
- Default gateway: `10.67.128.1`

Helpdesk use: confirm that the device received a valid address and has a gateway. An address beginning with `169.254` would often indicate that DHCP assignment failed.

### `ipconfig /all`

`ipconfig /all` adds details such as the adapter description, physical or MAC address, DHCP state, lease times, DHCP server, and DNS servers.

![Detailed network configuration displayed with ipconfig all](screenshots/05-ipconfig-all.png)

Important observations:

- Adapter: Amazon Elastic Network Adapter
- Physical address: `12-5C-43-60-98-2D`
- DHCP enabled: Yes
- DHCP server: `10.67.128.1`
- DNS server: `10.67.0.2`

Helpdesk use: investigate addressing, DHCP, DNS, incorrect adapters, expired leases, and configuration differences between a working and non-working device.

## 3. Connectivity and DNS Testing

### `ping example.com`

`ping` sends ICMP echo requests to test whether a destination responds. In this lab, the hostname resolved to an IP address, but all four requests timed out.

![Ping requests timing out](screenshots/06-ping-timeout.png)

This result alone does **not** prove that the server or network is down. A firewall or cloud network policy may block ICMP even when other traffic is allowed.

### `tracert example.com`

`tracert` attempts to show the route traffic takes through intermediate routers. Every hop timed out in this lab.

![Trace route requests timing out](screenshots/07-tracert-timeout.png)

Again, this does not automatically mean there is no route. Routers and firewalls may be configured not to return the ICMP responses that `tracert` expects.

### `nslookup example.com`

`nslookup` tests DNS resolution. The Windows server successfully contacted its configured DNS server and received IPv4 and IPv6 addresses for `example.com`.

![Successful DNS lookup](screenshots/08-nslookup-success.png)

### What the Combined Results Mean

| Evidence | Interpretation |
| --- | --- |
| The name resolved during `ping` | DNS resolution was working |
| `nslookup` returned addresses | The configured DNS server responded successfully |
| `ping` timed out | ICMP echo replies were blocked, dropped, or unavailable |
| Every `tracert` hop timed out | Trace-related ICMP responses were likely filtered |
| `netstat` showed established connections | The machine still had active network communication |

The correct helpdesk conclusion is not “the internet is down.” I would test the actual website or application, check whether other users are affected, and review firewall or network policy before escalating.

## 4. Active Connections, Ports, and Services

### `netstat`

`netstat` displays active network connections. The output included an established SSH connection on port 22, which matched the way I connected to the Windows server.

![Active connections displayed with netstat](screenshots/09-netstat-connections.png)

Helpdesk use: determine whether a device has an active connection to a remote system and identify connection states such as `LISTENING`, `ESTABLISHED`, and `TIME_WAIT`.

### `netstat -abon`

The options used were:

- `-a`: show active connections and listening ports
- `-b`: show the executable involved
- `-o`: show the process ID
- `-n`: show numerical addresses and port numbers

![Listening ports, services, executables, and PIDs displayed with netstat](screenshots/10-netstat-abon-services.png)

Examples visible in the output:

| Port | Process or service shown | Purpose |
| --- | --- | --- |
| 22 | `sshd.exe` | SSH remote access |
| 135 | `RpcEptMapper` hosted by `svchost.exe` | Windows RPC endpoint mapping |
| 3389 | `TermService` hosted by `svchost.exe` | Remote Desktop Services |

Helpdesk use: connect a listening port to its process or service, check whether an expected service is available, and provide a PID when escalating. The `-b` option may require administrator rights.

## 5. Process Troubleshooting

### `tasklist`

`tasklist` displays running processes, their PIDs, sessions, and memory usage.

![Running processes displayed with tasklist](screenshots/11-tasklist-processes.png)

Helpdesk use: investigate a frozen application, confirm whether a program is running, and locate a PID.

### Filtering for a Process

The following command filters the results to processes whose image name is `sshd.exe`:

```cmd
tasklist /FI "imagename eq sshd.exe"
```

![Tasklist filtered for sshd processes](screenshots/12-tasklist-filter-sshd.png)

### Ending a Process

After confirming the correct PID, a process can be ended with:

```cmd
taskkill /PID <PID>
```

I would first ask the user to save work and try closing the application normally. I would only use `/F` to force termination when necessary and authorized. I would also avoid killing `sshd.exe` during this remote lab because that could disconnect my SSH session.

## 6. Disk, Drivers, and System Files

### `chkdsk`

`chkdsk` checks the file-system structure and disk volume. Because `/F` was not specified, this scan ran in read-only mode and did not attempt repairs.

![Read-only chkdsk scan showing no problems](screenshots/13-chkdsk-no-errors.png)

Result: Windows scanned the file system and found no problems.

Helpdesk use: investigate file-system errors, disk-related warnings, or problems reading and writing files. Repair options should be scheduled carefully because they can require exclusive disk access or a restart.

### `driverquery`

`driverquery` displays installed device drivers, their types, and other details.

![Installed drivers displayed with driverquery](screenshots/14-driverquery-installed-drivers.png)

Helpdesk use: confirm whether a driver is installed and collect driver information while troubleshooting hardware, printers, display adapters, or network adapters.

### `sfc /scannow`

System File Checker scans protected Windows system files and attempts to repair corrupted copies.

![System File Checker completed with no integrity violations](screenshots/15-sfc-no-integrity-violations.png)

Result: Windows Resource Protection did not find any integrity violations.

Helpdesk use: investigate Windows instability, missing or damaged system components, or repeated operating-system errors after simpler checks have been completed.

## 7. Built-In Help and Long Output

Most Windows commands support `/?` to display usage and available options:

```cmd
ipconfig /?
tasklist /?
netstat /?
```

The `more` command can display a text file one page at a time:

```cmd
more file.txt
```

Long command output can also be piped into `more`:

```cmd
driverquery | more
```

This matters in helpdesk work because I do not need to memorize every switch. I need to know the core tools, understand what I am testing, and know how to check the command's built-in documentation.

## Command Reference

| Command | What it checks | Useful result |
| --- | --- | --- |
| `set` | Environment variables | User profile, paths, temporary folders |
| `ver` | Windows version | Operating-system build |
| `systeminfo` | System configuration | OS, hostname, memory, hotfixes, domain/workgroup |
| `ipconfig` | Basic IP configuration | IP address, subnet mask, gateway |
| `ipconfig /all` | Detailed adapter configuration | MAC, DHCP, lease, DNS |
| `ping <host>` | ICMP response | Reachability clue, latency, packet loss |
| `tracert <host>` | Route visibility | Where responses stop along a path |
| `nslookup <host>` | DNS resolution | DNS server and returned addresses |
| `netstat` | Active connections | Remote connections and states |
| `netstat -abon` | Ports, executables, and PIDs | Listening services and process ownership |
| `tasklist` | Running processes | Image names, PIDs, memory |
| `tasklist /FI "imagename eq <name>"` | Filtered process list | Matching processes only |
| `taskkill /PID <PID>` | Process termination | Ends a confirmed process |
| `chkdsk` | File-system health | Errors found or clean scan |
| `driverquery` | Installed drivers | Driver names and types |
| `sfc /scannow` | Protected system files | Corruption found or clean scan |
| `<command> /?` | Command documentation | Syntax and supported switches |
| `<command> \| more` | Paged output | Easier review of long results |

## Helpdesk Takeaways

- Collect system and network facts before changing anything.
- Use multiple tests and interpret them together.
- A failed ping is a clue, not a complete diagnosis.
- Confirm the exact process and PID before ending anything.
- Start with the least disruptive solution.
- Verify the user's original task after a fix.
- Document commands, results, changes, and the reason for escalation.

## Interview-Ready Summary

> I connected from a Linux AttackBox to a Windows Server 2022 machine over SSH, then used Windows Command Prompt to inspect the operating system, network configuration, DNS, active connections, listening services, processes, drivers, disk, and protected system files. One important finding was that ping and tracert timed out while DNS resolution and active connections still worked. I treated that as possible ICMP filtering rather than incorrectly calling it a complete network outage. I also practiced identifying the right process and PID, using low-risk checks first, verifying results, and documenting evidence for escalation.

## Source

Training room: [TryHackMe — Windows Command Line](https://tryhackme.com/room/windowscommandline)

The explanations and screenshots in this write-up document my own lab activity and understanding. Challenge answers, credentials, and flags are intentionally excluded.


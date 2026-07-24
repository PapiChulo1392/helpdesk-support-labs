# Windows Helpdesk Command Cheat Sheet

This sheet is a quick reminder of what each command can tell me. I still need to choose commands based on the user's symptoms and interpret the results together.

## System

```cmd
ver
systeminfo
set
```

- `ver`: Windows version and build
- `systeminfo`: hostname, OS, architecture, boot time, memory, hotfixes, adapters, and domain or workgroup
- `set`: environment variables such as `USERNAME`, `USERPROFILE`, `TEMP`, and `PATH`

## Network Configuration

```cmd
ipconfig
ipconfig /all
```

Check:

- Does the device have a valid IPv4 address?
- Is the default gateway present?
- Is DHCP enabled?
- Which DHCP and DNS servers are configured?
- Is the correct network adapter being used?
- Is there a `169.254.x.x` APIPA address that may indicate DHCP failure?

## Connectivity and DNS

```cmd
ping <hostname-or-IP>
tracert <hostname-or-IP>
nslookup <hostname>
```

Interpret carefully:

- A successful hostname lookup confirms DNS returned an address.
- A ping timeout may mean packet loss, an unreachable destination, or ICMP filtering.
- A tracert timeout may mean a router does not answer trace requests.
- Test the actual application or service before declaring an outage.

## Connections, Ports, and Services

```cmd
netstat
netstat -abon
```

Look for:

- `LISTENING`: a local service is waiting for connections
- `ESTABLISHED`: an active connection exists
- Local and remote ports
- The executable or service associated with a port
- The PID for additional process investigation

Common ports seen in this lab:

- 22: SSH
- 135: Windows RPC endpoint mapping
- 3389: Remote Desktop Services

## Processes

```cmd
tasklist
tasklist /FI "imagename eq notepad.exe"
taskkill /PID <PID>
```

Before ending a process:

1. Confirm the correct application and PID.
2. Ask the user to save work.
3. Try closing the application normally.
4. End the process only if necessary and authorized.
5. Verify that the issue is resolved.
6. Document what was ended and why.

## Disk, Drivers, and System Files

```cmd
chkdsk
driverquery
sfc /scannow
```

- `chkdsk`: checks the file-system structure; without `/F`, it does not repair errors
- `driverquery`: lists installed drivers
- `sfc /scannow`: checks protected Windows system files and repairs corruption when possible

## Built-In Help

```cmd
<command> /?
<command> | more
more file.txt
```

- `/?`: shows command syntax and switches
- `| more`: displays long output page by page
- `more file.txt`: displays a text file page by page

## Ticket Note Example

```text
Issue: User cannot reach a website by name.
Scope: One Windows device.
Checks: ipconfig /all, nslookup, ping, application test.
Results: Valid DHCP address and gateway. DNS returned an IP. Ping timed out.
Interpretation: Ping failure alone does not prove an outage; ICMP may be blocked.
Next step: Test the website over HTTPS, compare with another device, then escalate with timestamps and results if needed.
```


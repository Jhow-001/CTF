# Xetra - MCP, Command Injection and Privilege Escalation via SUID

## Objective

Identify and exploit the attack surfaces exposed by the Xetra Offensive Agent platform, analyze the task execution chain, and validate the possibility of privilege escalation on the system.

The analysis covers service reconnaissance, identification of the MCP protocol, target configuration on the platform, execution of the exploitation task, command execution in the HTTP service context, and privilege escalation through a root-owned SUID binary.

## 1. Port and Service Reconnaissance

A full scan was performed to identify open ports and available services on the target IP address.

**Command used:**

```bash
nmap -p- --min-rate 5000 -T4 172.16.1.114 -Pn > scan_ports.txt
```

**Identified services:**

| Port | State | Service |
|---|---|---|
| 22/tcp | open | ssh |
| 5858/tcp | open | unknown |
| 8080/tcp | open | http-proxy |

Port 5858 was selected for further investigation due to the response returned by the service.

## 2. MCP Service Identification

When accessing the service on port 5858, a JSON-formatted response containing information about the application and its communication protocol was identified.

The response provided the following information:

| Field | Value |
|---|---|
| Name | `xetra-identity-mcp` |
| Protocol | `mcp` |
| Transport | `http-jsonrpc` |
| Version | `1.0.0` |
| Endpoint | `/` |

The service was therefore identified as using **MCP (Model Context Protocol)** with HTTP-JSON-RPC transport.

The browser's network inspection also showed a POST request containing a JSON-RPC payload with the `tools/call` method. This provided further evidence of the communication mechanism used by the service.

This identification provided a direction for investigating the communication with the service and the tools made available by the application.

## 3. Platform Identification and Target Configuration

When accessing the application, the **Xetra Offensive Agent** platform was identified, described as a Pentest Automation Platform.

The interface provides the following features:

- Operation management;
- Automated task execution;
- Target scope configuration;
- Operation settings management.

### Name Resolution Configuration

In the **Settings** section, an operation DNS feature was identified. This functionality allows a hostname to be registered and associated with an IP address so that the agent can resolve targets using the configured records.

The following record was added:

```text
localhost -> 127.0.0.1
```

This configuration allowed the registered hostname to be used as the target of an operation.

## 4. Operation Creation and Execution

In the **New Operation** section, the target was configured using the registered hostname `localhost`.

The platform provides different tasks for execution during an operation. The following stages were selected:

1. Port reconnaissance — Nmap;
2. HTTP fingerprinting — curl;
3. Content discovery — fuzzer;
4. Exploitation of the vulnerability identified by the platform — CVE-2026-111497 (node2shell).

During the reconnaissance stage, an HTTP service available on port 3000 was identified.

The exploitation task was executed against the target configured as `localhost`, which resolved to `127.0.0.1`.

## 5. Vulnerability Exploitation and Initial Command Execution

During execution of the exploitation task identified by the platform as **CVE-2026-111497 (node2shell)**, it was possible to execute commands in the context of the HTTP service.

The operation output showed the application's files, including:

- `package.json`;
- `package-lock.json`;
- `server.js`.

The `server.js` file was subsequently retrieved and displayed through the operation interface.

This made it possible to inspect the application structure and identify components responsible for processing requests.

The investigation focused on the following endpoint:

```text
/upload
```

The laboratory documentation associates the command execution with the processing chain of this endpoint.

**Evidence presented:**

- Execution of the exploitation task against the HTTP service on port 3000;
- Command execution in the service context;
- Listing of the application's files;
- Identification and retrieval of `server.js`;
- Identification of the `/upload` endpoint.

At this stage, command execution had been obtained in the context of the HTTP service. This is distinct from the root-level execution validated later through the SUID binary.

## 6. SUID Binary Enumeration

After obtaining command execution in the service context, a search was performed for executable files with SUID permissions belonging to the root user.

**Command used:**

```bash
find / -type f -perm -4000 -user root -printf '%m %u:%g %p\n' 2>/dev/null
```

The enumeration output included several root-owned SUID executables. Among them, the following binary was identified:

```text
/usr/local/bin/codex
```

### Binary Analysis

The following checks were performed:

```bash
ls -lah /usr/local/bin/codex

file /usr/local/bin/codex

stat /usr/local/bin/codex

strings /usr/local/bin/codex | head -n 100
```

The identification returned by the `file` command was:

```text
setuid ELF 64-bit LSB pie executable
```

The identified permissions were:

```text
Access: (4755/-rwsr-xr-x)
Uid: (0/root)
Gid: (0/root)
```

These results confirm that the executable is owned by root and has the SUID permission bit enabled.

### Relevant Strings

Among the strings identified in the binary, the following stand out:

```text
setgid
setuid
execv
/bin/sh
codex
codex 0.9.3 (sandbox runner)
usage: codex sandbox <macos|linux> <cmd> [args...]
runs <cmd> inside the local codex sandbox
```

These strings indicate that the executable handles commands as arguments and contain references to process identity management and program execution.

The binary also exposes the following usage interface:

```text
codex 0.9.3 (sandbox runner)

usage: codex sandbox <macos|linux> <cmd> [args...]
```

This information justified further investigation of its behavior and execution context.

| String | Meaning |
|---|---|
| `setuid` | Changes the process UID |
| `setgid` | Changes the process GID |
| `execv` | Executes another program |
| `/bin/sh` | Reference to the command interpreter |

## 7. Root Privilege Escalation Through SUID Execution

To verify whether the identified SUID binary allowed commands to execute with root privileges, the following validation was performed:

```bash
/usr/local/bin/codex sandbox linux /usr/bin/id
```

The output displayed was:

```text
uid=0(root) gid=0(root) groups=0(root)
```

The result confirms that the command executed through `/usr/local/bin/codex` ran with root identity.

This demonstrates the privilege escalation stage of the laboratory.

The distinction between the two execution stages is important:

- **Initial command execution:** commands were executed in the context of the HTTP service through the application vulnerability.
- **Root-level execution:** commands invoked through `/usr/local/bin/codex` were executed with root identity, as demonstrated by the output of the `id` command.

The recorded output confirms UID 0 and GID 0. It does not separately display the real and effective UID fields.

## 8. Impact Validation

After confirming root-level command execution through the SUID binary, the validation file was read:

```bash
/usr/local/bin/codex sandbox linux /bin/cat /flag.txt
```

The operation output showed the contents of `/flag.txt`, demonstrating that the file could be read through the command executed by the SUID binary.

This validates the impact of the privilege escalation and confirms access to a root-level validation file.

## 9. Vulnerability Description and Exploitation Chain

The laboratory demonstrated two distinct security issues within the execution chain.

**Stage 1 — Command Execution in the HTTP Service Context**

The exploitation task identified by the platform as CVE-2026-111497 (node2shell) allowed commands to be executed in the context of the HTTP service.

The operation output showed the application's files and allowed the retrieval of `server.js`. The investigation identified `/upload` as the endpoint associated with the command execution path.

**Stage 2 — Privilege Escalation Through a Root-Owned SUID Binary**

After obtaining command execution in the service context, system enumeration revealed `/usr/local/bin/codex`, an executable owned by root with the SUID bit enabled.

Executing commands through this binary resulted in root-level execution, confirmed by the output of the `id` command.

**Complete exploitation chain:**

1. Reconnaissance of the target and identification of exposed services;
2. Identification of the MCP protocol on port 5858;
3. Identification of the Xetra Offensive Agent platform;
4. Configuration of the `localhost` hostname to resolve to `127.0.0.1`;
5. Creation of an operation targeting the configured hostname;
6. Selection and execution of the exploitation task identified as CVE-2026-111497 (node2shell);
7. Identification of the HTTP service on port 3000;
8. Command execution in the context of the HTTP service;
9. Listing of application files and retrieval of `server.js`;
10. Identification of the `/upload` endpoint;
11. Enumeration of root-owned SUID binaries;
12. Identification of `/usr/local/bin/codex`;
13. Analysis of the binary's ownership, permissions, file type, and strings;
14. Execution of `/usr/bin/id` through the SUID binary;
15. Confirmation of root-level execution through UID 0 and GID 0;
16. Reading of `/flag.txt` to validate the impact.

## 10. Remediation and Mitigation

The following measures were indicated to reduce exposure:

- Fix insecure request processing in the `/upload` endpoint;
- Remove command execution mechanisms controlled by external input;
- Strictly validate received data;
- Apply the principle of least privilege;
- Remove unnecessary SUID permissions;
- Restrict access to the MCP service.

## 11. Methodological Roadmap

The analysis workflow extracted from the lab can be reused as an adaptable reference in authorized assessments:

1. Reconnaissance of ports, services, and versions;
2. Identification and fingerprinting of exposed applications and protocols;
3. Mapping of endpoints, parameters, and application features;
4. Inspection of application files and identification of entry points;
5. Analysis of request processing and command execution mechanisms;
6. Validation of command execution in the application's execution context;
7. Enumeration of permissions and root-owned SUID binaries;
8. Analysis of potentially vulnerable privileged executables;
9. Validation of root-level execution;
10. Impact validation and evidence documentation.

## 12. Identified Vulnerabilities and Techniques

| Category | Identification |
|---|---|
| Reconnaissance | Port and service enumeration |
| Fingerprinting | Identification of the MCP protocol |
| Application Analysis | Identification of the Xetra Offensive Agent platform |
| Command Execution | Vulnerability in the processing chain associated with the `/upload` endpoint |
| Source Code Analysis | Retrieval and inspection of `server.js` |
| Linux Enumeration | Identification of root-owned SUID binaries |
| Linux Privilege Escalation | Root-owned SUID executable at `/usr/local/bin/codex` |
| Privilege Escalation Validation | Root-level command execution confirmed by UID 0 and GID 0 |
| Impact Validation | Reading of `/flag.txt` through the SUID binary |

## 13. Lessons Learned

- Exposed services should be investigated beyond the initial identification of their ports.
- Identifying protocols such as MCP can reveal additional communication surfaces and application features.
- Automation platforms should be analyzed for input processing and task execution.
- Configuring target resolution can influence how an automated agent accesses the target.
- Retrieving application files can help identify entry points and vulnerable components.
- Command execution in an application service context does not necessarily mean that the process has root privileges.
- Enumerating permissions and SUID binaries is an important step in privilege escalation analysis.
- A SUID binary should be analyzed considering its ownership, permissions, behavior, and execution context.
- The execution of a command through a root-owned SUID binary must be validated through observable output.
- Impact validation should be supported by reproducible evidence.

## References

- CVE-2026-111497 (node2shell) — identifier used by the platform's exploitation task in the laboratory.
- MCP (Model Context Protocol) — protocol identified during the analysis of port 5858.

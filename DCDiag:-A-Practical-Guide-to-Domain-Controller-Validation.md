# Dcdiag

## Introduction

Dcdiag (Domain Controller Diagnostics) is a command-line diagnostic utility included with Microsoft Windows Server that helps IT administrators test, troubleshoot, and monitor Active Directory Domain Services (AD DS) environments. It evaluates domain controller health, verifies critical Active Directory components, and identifies configuration problems that can affect domain authentication, directory replication, DNS resolution, and network communication.

The primary purpose of this Active Directory diagnostic tool is to detect domain controller errors before they cause authentication failures, replication delays, or domain-wide service interruptions. It performs a collection of built-in diagnostic tests that examine connectivity, directory services, replication status, DNS configuration, advertising, security permissions, and the consistency of domain controller operations.

Administrators can use the utility to check a single domain controller, evaluate all controllers within a domain, or perform targeted tests against specific Active Directory infrastructure components. Its results include test status, diagnostic messages, warnings, and error descriptions that help identify potential causes of infrastructure problems.

The command-line interface supports flexible testing through parameters that specify domain controllers, domains, test categories, and output formats. This makes it suitable for routine Active Directory health checks, incident investigation, infrastructure maintenance, and post-configuration validation.

Unlike continuous monitoring platforms, Dcdiag performs diagnostic checks when explicitly executed. It is particularly useful for Windows Server administrators responsible for maintaining reliable Active Directory environments, investigating domain controller failures, validating DNS integration, and troubleshooting multi-domain or multi-site networks. By combining its test results with Event Viewer logs, replication diagnostics, and DNS configuration checks, IT professionals can establish a clearer picture of domain health and identify infrastructure issues requiring corrective action.

## Dcdiag Commands, Parameters, and Active Directory Health Checks

The utility provides several command-line parameters for controlling diagnostic scope and selecting specific Active Directory tests. Running `dcdiag` without additional parameters performs a standard collection of diagnostic checks against the domain controller on which the command is executed.

Common command-line options include:

- `/s:ServerName` — specifies the domain controller to test instead of using the local computer.
- `/a` — tests all domain controllers in the current Active Directory site.
- `/e` — tests all domain controllers in the enterprise.
- `/c` — performs comprehensive testing, including additional diagnostic checks.
- `/q` — displays only error messages, reducing output during routine troubleshooting.
- `/v` — enables verbose output with additional diagnostic details.
- `/test:TestName` — runs a specific diagnostic test.
- `/skip:TestName` — excludes a specified test from execution.
- `/fix` — attempts supported automatic corrections for certain detected problems.
- `/f:FileName` — saves diagnostic results to a text file.

Frequently used diagnostic tests include `Connectivity`, which checks communication with a domain controller; `Advertising`, which verifies whether the controller correctly advertises its Active Directory services; `Replications`, which examines directory replication; `Services`, which checks required Windows services; and `DNS`, which evaluates DNS-related configuration and functionality.

For example, the following command checks a specific domain controller:

cmd

```cmd
dcdiag /s:DC01
```

To perform comprehensive diagnostics across the enterprise, use:

cmd

```cmd
dcdiag /e /c /v
```

To investigate DNS configuration issues, execute:

cmd

```cmd
dcdiag /test:DNS /v
```

Understanding these parameters allows administrators to perform focused Active Directory troubleshooting without running unnecessary tests.

## How to Troubleshoot Domain Controller and DNS Replication Problems with Dcdiag

One of the most common uses of Dcdiag is diagnosing domain controller health problems, particularly DNS failures, Active Directory replication errors, and connectivity issues. These problems can prevent users from authenticating, accessing network resources, or locating domain services.

When investigating a domain controller that experiences authentication failures, begin with a connectivity test:

cmd

```cmd
dcdiag /test:Connectivity /s:DC01
```

Next, verify that the server correctly advertises its domain controller roles:

cmd

```cmd
dcdiag /test:Advertising /s:DC01
```

If Active Directory replication is suspected, run:

cmd

```cmd
dcdiag /test:Replications /s:DC01
```

Replication errors may indicate network connectivity problems, DNS resolution failures, authentication issues, or unavailable replication partners. Dcdiag helps identify affected components, but additional investigation with `repadmin /replsummary` and `repadmin /showrepl` may be necessary to determine the exact cause.

DNS diagnostics are particularly important because Active Directory relies on DNS records to locate domain controllers and services through SRV records. Run:

cmd

```cmd
dcdiag /test:DNS /s:DC01 /v
```

Review the results for failed DNS registration, incorrect server configuration, missing records, and name resolution problems. Also verify that domain controllers use appropriate internal DNS servers rather than relying exclusively on external DNS resolvers.

For ongoing infrastructure maintenance, administrators should periodically execute comprehensive diagnostic checks and save the results:

cmd

```cmd
dcdiag /e /c /f:C:\Logs\dcdiag-results.txt
```

Compare diagnostic reports over time to identify recurring failures and newly introduced configuration issues. Dcdiag identifies symptoms and diagnostic failures; administrators should correlate its output with Windows event logs, DNS tests, and replication status before applying corrective changes.
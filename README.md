# Active Directory Home Lab — Windows Server 2022

A hands-on Windows domain services lab built in Oracle VirtualBox. The project documents the deployment and administration of an Active Directory domain, organizational units, user and security groups, shared folders, access controls, Group Policy, and a Windows client used for validation.

> **Status:** In progress. This repository is a working record of the lab based on the screenshots captured so far. Items marked as observations or follow-up checks are intentionally not presented as completed until they are verified.

## Project goals

- Deploy Windows Server 2022 and configure a domain controller.
- Install Active Directory Domain Services (AD DS) and DNS, then create the `lab.local` domain.
- Build a departmental OU structure for a fictional organization named ACME.
- Create domain user accounts and role-based security groups.
- Configure departmental file shares and NTFS/share permissions.
- Create Group Policy Objects (GPOs) to demonstrate user restrictions.
- Join a Windows client to the domain and test authentication, name resolution, connectivity, and policy behavior.

## Lab environment

| Component | Observed configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | `DC01` |
| Server OS | Windows Server 2022 Standard Evaluation |
| Domain | `lab.local` |
| Domain controller IPv4 | `192.168.56.10` (static address shown in configuration) |
| Client VM | `Client01` (Windows client; screenshot UI appears to be Windows 10) |
| Server memory / disk | 3 GB RAM / approximately 60 GB virtual disk |

The client screenshot shows more than one network/addressing context: its `ipconfig` output includes `10.0.2.15`, while the DC01 address tested by ping is `192.168.56.10`. The `nslookup lab.local` output also shows multiple addresses. This may indicate multiple virtual network adapters or stale/multiple DNS records. It is recorded as a validation item rather than silently treating the network as finalized.

## Logical topology

```mermaid
flowchart TB
    subgraph VBOX[Oracle VirtualBox lab]
      DC[DC01
Windows Server 2022
192.168.56.10
AD DS + DNS + GPO + File Shares]
      CL[Client01
Windows client
Domain-joined workstation]
      CL <-->|DNS / domain authentication / SMB / policy| DC
    end
```

## Active Directory design

- **Domain:** `lab.local`
- **Organization:** `ACME`
- **Organizational Units shown:** Computers, Finance, Groups, HR, IT, Sales
- **User accounts shown:** John Smith and Sarah Johnson
- **Security groups shown:** IT-Admins, Finance access, Sales access

The screenshots show John Smith being added to `IT-Admins`. Sarah Johnson is shown in the HR OU and her membership tab shows the default `Domain Users` group. The Finance and Sales access groups are visible under the Groups OU.

## Implementation and evidence

### 1. Server installation and preparation

Windows Server 2022 was installed in a VirtualBox VM named `DC01`. Server Manager and Local Server properties were opened to review the server configuration.

Evidence: [`screenshots/01-server-setup/`](screenshots/01-server-setup/)

### 2. Network configuration

A static IPv4 address of `192.168.56.10` and subnet mask `255.255.255.0` were entered for the server. The preferred DNS address was set to `192.168.56.10`, so the domain controller can use its own DNS service after AD DS/DNS deployment.

Evidence: [`screenshots/02-network-configuration/`](screenshots/02-network-configuration/)

### 3. Active Directory Domain Services

The AD DS configuration wizard was used to promote `DC01` as a domain controller and create the new forest/domain `lab.local`. Active Directory Users and Computers (ADUC) was then opened and the `ACME` OU structure was created.

Evidence: [`screenshots/03-active-directory-structure/`](screenshots/03-active-directory-structure/)

### 4. Users and security groups

The lab includes user accounts for John Smith and Sarah Johnson. An `IT-Admins` security group was created, and John Smith was selected as a member. Additional groups named `Finance access` and `Sales access` are visible in the Groups OU.

Evidence: [`screenshots/04-users-and-groups/`](screenshots/04-users-and-groups/)

### 5. File shares and access permissions

A `C:\CompanyShares` directory was created with departmental folders, including `IT` and `Finance`. The screenshots show NTFS permissions being configured for `IT-Admins` and `Finance access`, as well as share-level permissions for the IT share. A client-side access-denied result was captured while testing `\DC01\it`.

**Important permissions note:** Windows evaluates both share permissions and NTFS permissions for network access; the effective access is the more restrictive combination. The screenshots document configuration steps and a denied-access test, but they do not yet prove the final intended access for every department. The final report should include positive and negative tests for each group once those tests are completed.

Evidence: [`screenshots/05-file-sharing-and-permissions/`](screenshots/05-file-sharing-and-permissions/)

### 6. Group Policy

The screenshots show creation/editing of a GPO named `GPO HR RESTRICT CONTROL PANEL` and policy settings for:

- **Prohibit access to Control Panel and PC settings** — shown as Enabled.
- **Prevent access to the command prompt** — shown as Enabled, with script processing set to No.

A client-side restriction message is captured, and `gpupdate /force` completed successfully on the server in a separate screenshot. A successful `gpupdate` confirms that the update command completed; it does not by itself prove that a particular GPO applied to the intended user. The GPO link, security filtering, resultant policy, and client-side behavior should be verified in the final validation pass.

Evidence: [`screenshots/06-group-policy/`](screenshots/06-group-policy/)

### 7. Client and network validation

The client evidence includes a successful ping to `192.168.56.10` with no packet loss, an `nslookup lab.local` result, and a domain-join credential prompt. The screenshots also include a `whoami` result showing `lab\administrator` and successful computer/user policy update messages.

Evidence: [`screenshots/07-client-validation/`](screenshots/07-client-validation/)

## Validation checklist

- [x] Windows Server 2022 VM installed and running.
- [x] `DC01` configured with the static IPv4 address shown above.
- [x] `lab.local` domain visible in ADUC.
- [x] ACME departmental OU structure visible.
- [x] John Smith and Sarah Johnson user accounts visible.
- [x] IT-Admins, Finance access, and Sales access groups visible.
- [x] File-share and NTFS permission configuration captured.
- [x] Control Panel and command-prompt GPO settings captured as Enabled.
- [x] Ping to `192.168.56.10` succeeded in the captured client test.
- [x] `gpupdate /force` reported successful completion in the captured command output.
- [ ] Confirm Client01 is joined to `lab.local` and capture `systeminfo` or System Properties showing the domain.
- [ ] Confirm DNS on Client01 points to the domain controller and remove unintended/stale DNS A records or adapter registrations.
- [ ] Run `ipconfig /all`, `nslookup DC01.lab.local`, and `nslookup lab.local` after DNS cleanup.
- [ ] Run `gpresult /r` (or `gpresult /h report.html`) on Client01 under the test user to prove which GPOs applied.
- [ ] Verify the HR restrictions against an HR user and confirm the intended users in other OUs are not unintentionally restricted.
- [ ] Test IT, Finance, and Sales shares using an authorized account and an unauthorized account; record both successful and denied results.
- [ ] Capture final folder ACLs and share permissions after the tests.

## Key commands used

```powershell
# Display the current signed-in identity
whoami

# Refresh computer and user Group Policy
gpupdate /force

# Display IP configuration (run on client and server)
ipconfig /all

# Test connectivity to the domain controller
ping 192.168.56.10

# Query domain DNS
nslookup lab.local
nslookup DC01.lab.local

# Confirm applied Group Policy (run on Client01 as the test user)
gpresult /r
```

## Skills demonstrated

Windows Server administration · Active Directory Domain Services · DNS fundamentals · IPv4 configuration · Organizational Unit design · User and group administration · NTFS permissions · SMB share permissions · Group Policy Management · Windows client domain integration · Troubleshooting and validation · Virtualization

## Repository layout

```text
active-directory-home-lab/
├── README.md
├── .gitignore
└── screenshots/
    ├── 01-server-setup/
    ├── 02-network-configuration/
    ├── 03-active-directory-structure/
    ├── 04-users-and-groups/
    ├── 05-file-sharing-and-permissions/
    ├── 06-group-policy/
    └── 07-client-validation/
```

## Notes

This is a home lab using fictional ACME users and groups. Screenshots are included as implementation evidence. Before publishing publicly, review screenshots for personal information, machine identifiers, license details, or other data you do not want exposed. No passwords or production credentials should be committed to this repository.

# AD User Lifecycle Management — Onboarding to Offboarding SOP

A hands-on Active Directory lab that walks one employee (`kpc kachi paul chima`) through a full lifecycle: onboarding, a department change, and offboarding. Built on a self-hosted Windows domain, with Group Policy applied per department and written procedures a new IT hire could follow.

---

## Documents in this repo

| Document | Purpose |
|---|---|
| [New Hire Onboarding SOP](New-Hire-Onboarding-SOP.md) | Step-by-step procedure for creating and verifying a new user |
| [Employee Offboarding Checklist](Employee-Offboarding-Checklist.md) | Checklist for disabling and retaining a departing user's account |

---

## 1. Environment

| Component | Detail |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Domain controller | Windows Server 2022 Standard Evaluation (Desktop Experience), hostname `DC01` |
| Client | Windows 10 Pro, hostname `CLIENT01` |
| Domain | `corp.local` (NetBIOS: `CORP`) |
| Lab network | VMnet1 (host-only), `192.168.56.0/24`, VMware DHCP disabled |
| DC01 | `192.168.56.10` (static), DNS points to itself |
| CLIENT01 | `192.168.56.101` (static), DNS points to `192.168.56.10` |
| Internet access | Second NAT adapter on DC01 (updates only) |



## 2. Architecture

```mermaid
flowchart LR
    subgraph LAB["VMnet1 Host-only: 192.168.56.0/24"]
        DC["DC01<br/>Windows Server 2022<br/>AD DS + DNS<br/>192.168.56.10"]
        CL["CLIENT01<br/>Windows 10 Pro<br/>192.168.56.101"]
    end
    NAT["VMware NAT<br/>(DC01 internet / updates)"]
    CL -- "DNS + Kerberos + Group Policy" --> DC
    DC --- NAT
```


## 3. Directory design

```
corp.local
└── Corp
    ├── Sales            -> Sales-Policy (GPO), group: Sales-Team
    ├── IT               -> IT-Policy (GPO),    group: IT-Team
    ├── HR
    ├── Finance
    └── Disabled Users   (holding OU for offboarded accounts)
```

Departments are separated into OUs so Group Policy can be targeted per department, to mirror  how a real company is structured.

## 4. Group Policy objects

**Sales-Policy** (linked to Sales OU, User Configuration)
- Map network drive `S:` to `\\DC01\SalesShare` (Group Policy Preferences)
- Set desktop wallpaper from `\\DC01\Wallpaper\sales.jpg`
- Prohibit access to Control Panel and PC settings

**IT-Policy** (linked to IT OU)
- User: deny access to all removable storage classes (USB storage block)
- Computer: allow Remote Desktop connections

## 5. Setup summary

1. Built the `DC01` VM, set a static IP on the host-only adapter, renamed the server.
2. Installed AD DS and DNS, promoted the server to a domain controller in a new forest, `corp.local`.
3. Created the OU structure and the `Sales-Team` and `IT-Team` security groups.
4. Created the shared folders `SalesShare` and `Wallpaper` with permissions limited to the right groups.
5. Created and linked the two GPOs.
6. Built `CLIENT01`, set a static IP and DNS pointing to the DC, and joined it to `corp.local`.

## 6. Lifecycle simulation

### Onboarding
- Created `jdoe` in the Sales OU, added to `Sales-Team`, and required a password change at first logon.
- Signed in on `CLIENT01` as `CORP\kpc` and confirmed the forced password change.
- `gpresult /r` listed `Sales-Policy` under applied user GPOs, and Control Panel was blocked.

### Role change (Sales to IT)
- Moved `kpc` to the IT OU, removed `Sales-Team`, added `IT-Team`.
- After signing out and back in, `gpresult /r` listed `IT-Policy` and no longer listed `Sales-Policy`.
- Control Panel opened normally, confirming the Sales restriction no longer applied.

### Offboarding
- Disabled the account, removed group memberships, and moved it to the Disabled Users OU.
- Recorded the disable date and planned deletion date (90-day retention) in the account description.
- Confirmed a sign-in attempt as `jdoe` is rejected.

## 7. Evidence

Screenshots are in the [images folder](images/).

| Stage | Screenshot |
|---|---|
| New Staff login and password change | ![New Staff login and password change](images/images01-newstaff.png) |
| Staff offboarding | ![Staff offboarding](images/images02-staff-offboarding.png) |
| DC promotion summary | ![DC promotion summary](images/images03-promotion-summary.png) |
| ADUC showing DC01 in Domain Controllers | ![ADUC showing DC01 in Domain Controllers](images/images04-aduc-dc01.png) |
| OU structure and groups | ![OU structure and groups](images/images05-ou-tree.png) |
| Group Policy Management with both GPOs linked | ![Group Policy Management with both GPOs linked](images/images06-gpmc-linked.png) |
| CLIENT01 joined to the domain | ![CLIENT01 joined to the domain](images/images07-domain-join.png) |
| Onboarding: new user and group membership | ![Onboarding: new user and group membership](images/images08-kpc-created.png) |
| Before role change: `gpresult /r` with `Sales-Policy` | ![Before role change: gpresult with Sales-Policy](images/images09-gpresult-sales.png) |
| After role change: `gpresult /r` with `IT-Policy` | ![After role change: gpresult with IT-Policy](images/images10-gpresult-it.png) |
| Offboarding: disabled account in Disabled Users | ![Offboarding: disabled account in Disabled Users](images/images11-kpc-disabled.png) |
| Disabled account sign-in rejected | ![Disabled account sign-in rejected](images/images12-login-rejected.png) |
| Control Panel blocked on the new staff PC | ![Control Panel blocked on the new staff PC](images/mages13-cpanel.png) |
 

## 8. Troubleshooting log

Real problems hit during the lab, and what I did about them.

| Issue | What I did | Result |
|---|---|---|
| Domain user sign-in returned "incorrect password" | Checked the `CORP\username` format and the keyboard layout (symbols like `@` differ by layout), then reset the password in ADUC with the unlock option | Resolved, sign-in worked |
| Both NIC adapters showed as "Unidentified network" and I couldn't tell which was host-only | Matched adapter MAC addresses between `ipconfig /all` and the VMware network adapter settings, then renamed them `LAN` and `NAT` | Resolved |
| `D:` showed up in File Explorer instead of a network drive | Identified it as the virtual CD/DVD drive holding the install ISO | Not an error |



## 9. Not tested

- **Wallpaper policy:** configured, but the client was unactivated Windows 10, which restricts personalization settings, so I will not rely on it as evidence.
- **USB storage block:** configured and shown as applied in `gpresult /r`, but not tested with a physical USB device.
- **Remote Desktop policy:** a Computer Configuration setting, so it only affects computer accounts inside the IT OU. `CLIENT01` stayed in the default Computers container.


<div align="center">

# 🔐 Lab 2 — Kerberos Authentication
### Cross-Platform Secure Network Authentication

![Kerberos](https://img.shields.io/badge/Kerberos-MIT%20krb5-red?style=for-the-badge&logo=linux&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-Traffic%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **Module:** Identity & Access Management (IAM) — 4th Year Computer Engineering, Polytech Sousse  
> **Instructor:** Maryem Cherif &nbsp;|&nbsp; **Duration:** 1h30 &nbsp;|&nbsp; **Date:** March 19, 2026

</div>

---

## 📖 What is this?

This lab covers a **full Kerberos setup from scratch** on Ubuntu 24.04 — configuring a KDC, creating principals and service SPNs, running the complete ticket lifecycle, and capturing the authentication traffic live in Wireshark.

Everything ran on a single VMware VM (loopback network), realm `STUDENT.LAB`, IP `192.168.145.133`.

---

## ⚙️ What Was Done

### Exercise 1 — KDC Server Configuration
- Installed `krb5-kdc`, `krb5-admin-server`, `krb5-user`
- Initialized the `STUDENT.LAB` realm with `krb5_newrealm`
- Configured `/etc/krb5.conf` (realm, KDC address, ticket lifetimes, logging)
- Configured `/etc/krb5kdc/kadm5.acl` (admin access rules)
- Started and enabled both services (`krb5-kdc` + `krb5-admin-server`)
- Created principals: `admin/admin`, `omrane@STUDENT.LAB`, `testuser@STUDENT.LAB`

```bash
sudo apt install krb5-kdc krb5-admin-server krb5-user -y
sudo krb5_newrealm
sudo systemctl enable --now krb5-kdc krb5-admin-server

sudo kadmin.local
  addprinc admin/admin
  addprinc omrane@STUDENT.LAB
  addprinc testuser@STUDENT.LAB
  listprincs
```

---

### Exercise 2 — Service Principal Names (SPN)
- Created SPNs for **SSH** (`host/omrane@STUDENT.LAB`) and **HTTP** (`http/omrane@STUDENT.LAB`)
- Used `-randkey` to generate strong random keys (no human password for services)
- Exported keys to keytab files (`/etc/krb5.keytab`, `/etc/http.keytab`)
- Verified keytabs with `klist -k`

```bash
sudo kadmin.local
  addprinc -randkey host/omrane@STUDENT.LAB
  ktadd -k /etc/krb5.keytab host/omrane@STUDENT.LAB

  addprinc -randkey http/omrane@STUDENT.LAB
  ktadd -k /etc/http.keytab http/omrane@STUDENT.LAB

sudo klist -k /etc/krb5.keytab
sudo klist -k /etc/http.keytab
sudo chmod 600 /etc/krb5.keytab /etc/http.keytab
```

---

### Exercise 3 — Authentication Lifecycle with kinit
Full ticket lifecycle tested end to end:

| Step | Command | Result |
|------|---------|--------|
| Get TGT | `kinit omrane@STUDENT.LAB` | TGT valid 10h, renewable 7d |
| Inspect | `klist -e` | AES256-CTS-HMAC-SHA1-96 confirmed |
| Renew | `kinit -R` | New expiry without re-entering password |
| Destroy | `kdestroy` | Cache cleared — `No credentials cache found` |
| Service ticket | `kvno host/omrane@STUDENT.LAB` | TGT + ST both visible in `klist` |
| Keytab auth | `kinit -kt /tmp/user.keytab omrane@STUDENT.LAB` | Zero password prompt — fully automatic |

---

### Exercise 4 — Wireshark Traffic Capture
Captured the full Kerberos exchange on the **loopback (`lo`) interface** (KDC and client on same machine):

| Pkt | Type | Size | Info |
|-----|------|------|------|
| 1 | `AS-REQ` | 245 B | cname `omrane` visible in clear — no password sent |
| 2 | `KRB Error` | 277 B | `PREAUTH_REQUIRED` — client must retry with timestamp |
| 3 | `AS-REQ` | 340 B | Retry with encrypted pre-auth timestamp |
| 4 | `AS-REP` | 878 B | TGT issued — encrypted with AES256, opaque to client |
| 5 | `TGS-REQ` | 1059 B | Service ticket request for `host/omrane` |
| 6 | `TGS-REP` | 1063 B | Service ticket issued — encrypted with service key |

> **Total time AS-REQ → TGS-REP:** ~12 seconds (7s = user typing password, TGS exchange < 1ms)

**Filter used in Wireshark:**
```
kerberos
```

**Key observation:** Passwords **never appear** on the wire. Only derived encrypted keys travel. The only cleartext elements are: `cname` (username), `realm`, and `sname` (service name).

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│              Ubuntu 24.04 VM — 192.168.145.133       │
│                                                      │
│  ┌──────────────┐        ┌──────────────────────┐   │
│  │   Client     │        │   KDC (krb5kdc)      │   │
│  │  (kinit /    │◄──────►│   AS + TGS           │   │
│  │   kvno /     │  :88   │   Realm: STUDENT.LAB │   │
│  │   klist)     │        └──────────────────────┘   │
│  └──────────────┘        ┌──────────────────────┐   │
│                          │  Admin Server        │   │
│                          │  (kadmind) :749      │   │
│                          └──────────────────────┘   │
│                                                      │
│  Wireshark → loopback (lo) → kerberos filter        │
└─────────────────────────────────────────────────────┘
```

---

## 📁 Repo Structure

```
.
├── README.md
├── report/
│   └── TP2_Kerberos_Report.pdf     # Full lab report with screenshots
├── config/
│   ├── krb5.conf                   # Main Kerberos config
│   └── kadm5.acl                   # Admin access control
└── screenshots/
    ├── ex1_services_status.png     # KDC + admin server active
    ├── ex1_listprincs.png          # All created principals
    ├── ex2_keytabs.png             # klist -k outputs
    ├── ex3_klist_tgt_st.png        # TGT + service ticket
    ├── ex3_kdestroy.png            # Ticket destruction
    ├── ex3_keytab_auth.png         # Passwordless auth
    └── ex4_wireshark_*.png         # Full packet capture
```

---

## 🔑 Key Takeaways

- **Kerberos never sends passwords** — only encrypted timestamps and derived keys travel on the wire
- **TGT vs Service Ticket** — TGT proves identity to the KDC; ST proves identity to a specific service
- **-randkey** is mandatory for SPNs — services use keytabs, not passwords
- **AES256-CTS-HMAC-SHA1-96** is the default cipher in modern MIT Kerberos
- **Loopback capture** is required when KDC and client share the same machine
- Kerberos is the backbone of **Active Directory**, Linux PAM/SSSD, and enterprise SSO

---

## 🛠️ Tech Stack

| Tool | Role |
|------|------|
| `krb5-kdc` | Key Distribution Center (AS + TGS) |
| `krb5-admin-server` | Principal administration daemon |
| `krb5-user` | Client tools: kinit, klist, kdestroy, kvno |
| `kadmin.local` | Local KDC administration |
| `Wireshark 4.2.2` | Network traffic capture and analysis |
| `VMware Workstation` | Virtualization (Ubuntu 24.04 guest) |

---

<div align="center">

**Polytech Sousse — 4th Year Computer Engineering**  
*IAM Module — Session 4: Kerberos Authentication*

</div>

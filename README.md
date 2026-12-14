### Ali Ganiyev — Security Researcher

Independent security researcher focused on vulnerability discovery and patch development in
software — threat-intelligence platforms, offensive-security tooling, and the Linux
kernel. The work below includes upstream patches, vendor advisories, and vendor-confirmed reports.

---

#### CVEs

| CVE | Project | Vulnerability | Fixed in |
|---|---|---|---|
| [CVE-2026-121139](https://www.cve.org/CVERecord?id=CVE-2026-121139) | Rapid7 **Metasploit Framework** | Missing authentication in the `msf-ws` REST API (CWE-306). A bootstrap exemption in `ApiToken#authenticate!` returned success whenever `msf.auth_initialized` was false, short-circuiting the `AdminApiToken` check — so an unauthenticated caller could `POST /api/v1/users` and create the first **administrator**. CVSS 3.1 **7.8 High**. | 6.5.9 — [PR #22039](https://github.com/rapid7/metasploit-framework/pull/22039), [commit 8d42a68](https://github.com/rapid7/metasploit-framework/commit/8d42a68839564e9611e831367ddfd32d886e1211) |
| [CVE-2026-9084](https://nvd.nist.gov/vuln/detail/CVE-2026-9084) | **MISP** | OIDC authentication bypass under insecure IdP configurations, allowing account takeover via **email claim spoofing**. Credited as discoverer. | [PR #10784](https://github.com/MISP/MISP/pull/10784) |
| [CVE-2026-132038](https://www.cve.org/CVERecord?id=CVE-2026-132038) | Rapid7 **Metasploit Framework** | Vulnerability discovered and responsibly disclosed to the Rapid7 Metasploit security team. Assigned CVE-2026-132038 with **discovery credit attributed to Ali Ganiyev**, as confirmed by Rapid7. | Vendor-confirmed CVE assignment — acknowledgment from the Metasploit security team. |

> CVE-2026-121139 was reported independently by two researchers; credit is shared.

#### Vendor-confirmed reports

- **ClamAV — PESpin unpacker** — Reported an out-of-bounds read in `libclamav/spin.c` and provided an AddressSanitizer reproducer. Cisco engineering confirmed the issue and plans a fix; it is tracked internally as `CLAM-3205`. Cisco PSIRT assessed that the bounded read has no security impact requiring a CVE or security advisory.

- **django-helpdesk** — Reported a staff-level information disclosure involving `ticket.merged_to` in the follow-up comment template context. Fixed in version **2.6.2** and tracked as `GHSA-9q63-wx3v-c32c`; a CVE was requested.

#### Upstream patches and credited reports

- **Debian — openvas-scanner & gsad packaging (Greenbone/OpenVAS)** — Local privilege escalation from the `_gvm` service account to root (CWE-59). The logrotate fragments ran a `postrotate` script as root that `chown`ed `/var/log/gvm/*.log.*` without `-h` and with an unquoted glob; because `/var/log/gvm` is owned by `_gvm`, a planted symlink made root hand ownership of arbitrary files to `_gvm`. Reported to the Debian Security Team, filed as severity **grave**, and fixed by removing the `postrotate` block (openvas-scanner 23.45.1-3, gsad 25.2.0-3). Affected Kali Linux, which ships these packages. CVSS 3.1 **7.8 High**. CVE requested.
  [Bug #1153367 — openvas-scanner](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153367) · [Bug #1153366 — gsad](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1153366)

- **Linux Kernel (stable 6.6.144)** — `ksmbd: OOB read regression in smb_check_perm_dacl() ACE-walk loops`
  Fixed an out-of-bounds read regression in the kernel SMB server (ksmbd).
  [Patch — lore.kernel.org](https://lore.kernel.org/stable/)
  `Signed-off-by: Ali Ganiyev <ali.qaniyev@gmail.com>`

- **TheHive Project / Cortex-Analyzers** — [PR #1456](https://github.com/TheHive-Project/Cortex-Analyzers/pull/1456): EmlParser security hardening (safe attachment filenames, removed insecure `umask`/world-writable directory creation). Credited as discoverer.

- **TheHive Project / Cortex-Analyzers** — [PR #1457](https://github.com/TheHive-Project/Cortex-Analyzers/pull/1457): UnshortenLink SSRF host-filter hardening, follow-up to CVE-2019-7652. Credited as discoverer.

---

**Projects:**

- [Researcher](https://github.com/aliganiyev/Researcher) — this portfolio, in detail

<sub>Research above is conducted and disclosed in a personal capacity.</sub>

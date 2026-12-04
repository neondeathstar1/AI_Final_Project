# Advisory & Vulnerability Sources (Partner A)

- **CVE-2011-2523 (vsftpd 2.3.4 Backdoor):** https://nvd.nist.gov/vuln/detail/CVE-2011-2523
- **CWE-306 (Anonymous FTP / Missing Authentication):** https://cwe.mitre.org/data/definitions/306.html
- **CVE-2008-0166 (OpenSSH Debian Predictable PRNG):** https://nvd.nist.gov/vuln/detail/CVE-2008-0166
- **CWE-319 (Cleartext Telnet Transmission):** https://cwe.mitre.org/data/definitions/319.html
- **CVE-2011-3192 (Apache HTTP Server Range Header DoS):** https://nvd.nist.gov/vuln/detail/CVE-2011-3192
- **CVE-2007-2447 (Samba 3.0.20 Username Map Script):** https://nvd.nist.gov/vuln/detail/CVE-2007-2447
- **CVE-2010-2075 (UnrealIRCd 3.2.8.1 Backdoor):** https://nvd.nist.gov/vuln/detail/CVE-2010-2075
- - **SMB guest share permissions:** [Samba `smb.conf` manual](https://www.samba.org/samba/docs/current/man-html/smb.conf.5) (`guest ok`, `read only`, and `write list`).

## Partner B: Juice Shop web findings

- **WEB-01: Missing Content-Security-Policy response header.** [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- **WEB-02: HTTP 200 without an HTTPS redirect on the tested request.** [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)[1]

# NSE categories and what they mean for an engagement

| Category | What it does | Default stance |
|---|---|---|
| `safe` | Designed not to crash services, use large bandwidth or exploit anything | OK for in-scope targets |
| `default` | Run by `-sC`. Mostly safe, a few are intrusive | Check each script |
| `discovery` | Queries for more information (registries, SNMP, directory services) | Usually OK; some query third parties |
| `version` | Extends `-sV` detection | OK with `-sV` |
| `auth` | Checks authentication settings, e.g. anonymous login | Ask first if it attempts logins |
| `broadcast` | Sends broadcast traffic on the local network | Only on approved local segments |
| `external` | Sends data to third-party services (e.g. WHOIS, geolocation) | Ask first: leaks target names to third parties |
| `intrusive` | May crash services, use lots of resources or be seen as malicious | Needs explicit permission |
| `vuln` | Checks for specific known vulnerabilities | Needs permission unless also `safe` |
| `brute` | Guesses credentials | Needs explicit permission; risk of lockout |
| `exploit` | Actively exploits a vulnerability | Needs explicit permission |
| `dos` | May cause denial of service | Do not run unless the engagement is a DoS test |
| `fuzzer` | Sends unexpected input | Needs explicit permission |
| `malware` | Checks for signs of infection or backdoors | Usually OK; confirm with the client |

A script can belong to several categories. The most restrictive one decides the stance. Check with `nmap --script-help <script>` on the tools host, which prints the categories for the installed version.

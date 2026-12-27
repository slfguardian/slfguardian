<p align="center">
  <a href="https://slfguardian.com"><img src="assets/logo.png" alt="SLF Guardian" width="420"></a>
</p>

<h3 align="center">SLF Guardian — External Attack Surface &amp; Web Security Platform</h3>

<p align="center">Automated external web security scanning, continuous monitoring, and CI/CD &amp; MCP security tooling.</p>

SLF Guardian scans public websites from the outside, without logging in and without attack tests, and reports the security score, grade and findings with a fix for each one. The same checks are available as a free web scanner, as single-purpose checkers, as a GitHub Action for CI/CD, and as an MCP server and dependency checks for AI coding agents.

**Website:** [slfguardian.com](https://slfguardian.com) · **Free scan:** [slfguardian.com/scan](https://slfguardian.com/scan) · **Customer panel:** [app.slfguardian.com](https://app.slfguardian.com)

## Products and tools

| Product | What it does | Links |
| --- | --- | --- |
| **Free External Security Scanner** | Passive outside-in scan of a public website: score, letter grade, findings with fixes, A4 PDF report and live badge | [slfguardian.com/scan](https://slfguardian.com/scan) |
| **14 Free Security Checkers** | Single checks for security headers, CSP, HSTS, SSL/TLS, SPF, DMARC, DKIM, CORS, cookies, clickjacking, security.txt, robots.txt, exposed files and email security | [slfguardian.com/tools](https://slfguardian.com/tools) |
| **GitHub Action** (`website-security-action`) | CI/CD security gate: writes the score, grade and findings to the job summary and can fail the job below a score limit | [github.com/slfguardian/website-security-action](https://github.com/slfguardian/website-security-action) |
| **SLF Guardian MCP Server** (`slf-guardian-mcp`) | Eight pre-action security checks for AI agents: code audit, packages, prompt injection, commands, domains, site scan, MCP servers and data leaks | [github.com/slfguardian/slf-guardian-mcp](https://github.com/slfguardian/slf-guardian-mcp) · [mcp.slfguardian.com](https://mcp.slfguardian.com/) |
| **Package Guard** (`package-guard`) | Checks npm, PyPI, Go, Rust, Maven and RubyGems dependencies added or changed in a pull request, including lockfiles, before they are installed; CLI for GitLab, Bitbucket, Jenkins, CircleCI and pre-commit | [slfguardian.com/package-guard](https://slfguardian.com/package-guard) · [github.com/slfguardian/package-guard](https://github.com/slfguardian/package-guard) · [CLI](https://github.com/slfguardian/slf-package-guard) |
| **Sample Executive & Technical Reports** | Sample PDF reports in English, Turkish, German and French | [slfguardian.com/sample-report](https://slfguardian.com/sample-report) |

## Free external security tools

Single-purpose checkers that run in the browser, with no sign-up. All 14 are listed at [slfguardian.com/tools](https://slfguardian.com/tools).

- [Security Headers Checker](https://slfguardian.com/security-headers-checker)
- [CSP Header Checker](https://slfguardian.com/csp-header-checker)
- [SSL/TLS Checker](https://slfguardian.com/ssl-tls-checker)
- [DMARC Checker](https://slfguardian.com/dmarc-checker)
- [CORS Header Checker](https://slfguardian.com/cors-header-checker)
- [Cookie Security Checker](https://slfguardian.com/cookie-security-checker)

**Services:** [Penetration testing](https://slfguardian.com/pentest) · [Periodic external security scanning](https://slfguardian.com/security)

## Quick start

Add the website security gate to a GitHub Actions workflow:

```yaml
- uses: slfguardian/website-security-action@v1
  with:
    domain: example.com
    min-score: "70"
```

Show the live security score badge in a README:

```markdown
[![SLF Guardian security score](https://slfguardian.com/badge/example.com.svg)](https://slfguardian.com/scan)
```

## Contact

SLF Guardian · [slfguardian.com](https://slfguardian.com) · [team@slfguardian.com](mailto:team@slfguardian.com)

# Security Policy

## Reporting a Vulnerability

We take the security of AudioPluginSuite seriously. If you believe you have found a security vulnerability, please report it to us responsibly.

### How to Report

**DO NOT** create a public GitHub issue for security vulnerabilities.

Instead, please:
1. Email us at: security@froth.audio (or create a private issue via GitHub's "Report a vulnerability" feature if available)
2. Provide detailed information about the vulnerability
3. Describe the steps to reproduce the issue
4. Suggest possible mitigations if applicable

### What We Expect

- Full details of the vulnerability, including the exact path and parameters required to exploit it
- Details on the underlying cause of the vulnerability
- Any known information about exploits or proof-of-concept code
- Your suggested mitigation or fix

### What We Commit To

- **Timely Response:** We will acknowledge your report within 48 hours
- **Confidentiality:** We will treat your report confidentially
- **No Public Blame:** We will not publicly blame or shame reporters
- **Regular Updates:** We will keep you informed about our progress
- **Credit:** With your permission, we will credit you in any security advisory

### Scope

This policy applies to:
- AudioPluginSuite source code and plugins
- Build scripts and CI/CD workflows
- Documentation and website content

### What Not To Report

- Features missing from the codebase (use Feature Request template)
- Cosmetic UI issues (use Bug Report template)
- Issues already reported publicly without prior notification
- Vulnerabilities in third-party libraries (JUCE, etc.) - these are handled by their maintainers

## Security Updates

Security updates are released as soon as practicable. Critical vulnerabilities may receive emergency releases outside the normal schedule.

For more information about our release process, see [release.yml](https://github.com/FROTH-Audio/AudioPluginSuite/blob/main/.github/workflows/release.yml).
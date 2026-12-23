# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | ✓ Yes     |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report vulnerabilities privately via [GitHub's private vulnerability reporting](https://github.com/clydegerber/icui18n/security/advisories/new).

You can expect:
- **Acknowledgement** within 5 business days
- **Status update** within 15 business days
- A fix or mitigation plan communicated before any public disclosure

## Security Considerations

`icui18n` loads compiled ICU resource bundles (`.res` files) from the directory each class names in `bundle_root`. ICU parses these files when they are loaded, so make sure the directories are writable only by trusted users and the bundles come from trusted sources.

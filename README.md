# Gorelo - CIPP Hosted Deployment

This repository manages our **CIPP (CyberDrain Improved Partner Portal)** hosted deployment configuration, documentation, and custom scripts.

## 🚀 Deployment Model

**Hosted/Sponsored CIPP** - $99/month subscription
Managed and hosted by CyberDrain team

### Advantages
- Automatic updates (within 48 hours of release)
- No Azure infrastructure management required
- Professional support included
- No maintenance overhead

## 📋 Repository Structure

```
Gorelo/
├── README.md                 # This file
├── .gitignore               # Git ignore patterns
├── docs/                    # Documentation
│   ├── setup-guide.md       # Initial setup and configuration
│   ├── tenant-onboarding.md # Process for adding new tenants
│   └── troubleshooting.md   # Common issues and solutions
├── config/                  # CIPP configurations
│   ├── standards/           # Standards configurations (JSON exports)
│   ├── templates/           # Policy and configuration templates
│   └── integrations/        # Integration configurations (sanitized)
├── scripts/                 # Custom automation scripts
│   ├── automation/          # PowerShell/automation scripts
│   └── reporting/           # Custom reporting scripts
└── notes/                   # Internal notes and changelog
    └── changelog.md         # Track deployment changes
```

## 🔗 Quick Links

- **CIPP Portal**: Access via your management portal URL (provided after sponsorship)
- **Official Documentation**: https://docs.cipp.app/
- **Sponsor Quick Start**: https://docs.cipp.app/setup/resources/sponsor-quick-start
- **GitHub Sponsors**: https://github.com/sponsors/KelvinTegelaar

## 📚 Getting Started

1. Review the [Setup Guide](docs/setup-guide.md) for initial configuration
2. Follow [Tenant Onboarding](docs/tenant-onboarding.md) to add your first tenant
3. Explore [CIPP Documentation](https://docs.cipp.app/) for features and capabilities

## 🔐 Security Notes

- **NEVER commit sensitive data** (API keys, passwords, tokens, tenant IDs)
- Use `.gitignore` to exclude sensitive files
- Sanitize all configuration exports before committing
- Review files before pushing to ensure no secrets are included

## 📝 Documentation

All documentation is maintained in the `docs/` folder:
- Initial setup and configuration
- Tenant management workflows
- Integration configurations
- Troubleshooting guides

## 🤝 Contributing

This repository is for internal team use. All team members should:
- Document configuration changes in `notes/changelog.md`
- Update relevant documentation when processes change
- Share useful scripts in the `scripts/` folder
- Follow security best practices

## 📞 Support

- **CIPP Support**: support@cipp.app
- **Documentation**: https://docs.cipp.app/
- **Discord Community**: Join via the CIPP website

---

**Last Updated**: 2026-01-20
**CIPP Version**: Hosted (Auto-updating)

# Standards Configurations

Store exported CIPP standards templates here.

## What Goes Here

- Custom standards templates (exported from CIPP as JSON)
- Baseline security configurations
- Compliance-specific standards (HIPAA, SOC2, etc.)
- Tenant-specific standard overrides

## Export from CIPP

1. Navigate to **Templates → Standards Templates**
2. Select the template to export
3. Click **Export** or copy the JSON
4. Save here with a descriptive filename
5. **Sanitize before committing** - remove tenant IDs and sensitive data

## Naming Convention

Examples:
- `baseline-security.json` - Basic security baseline
- `enhanced-mfa.json` - Enhanced MFA requirements
- `compliance-hipaa.json` - HIPAA compliance standards
- `conditional-access-baseline.json` - CA policies

## Before Committing

- [ ] Remove tenant-specific IDs
- [ ] Remove any sensitive data
- [ ] Use placeholders for variable values
- [ ] Add documentation comment in file
- [ ] Update this README if adding new categories

---

**Note**: This directory is currently empty. Add your first standard template after configuring CIPP.

# Configuration Files

This directory contains CIPP configuration exports and templates.

## Directory Structure

```
config/
├── README.md                 # This file
├── standards/                # Standards configurations (exported as JSON)
├── templates/                # Policy and configuration templates
└── integrations/             # Integration configurations (sanitized)
```

## Standards Directory

Store exported CIPP standards configurations here.

### What to Store

- Custom standards templates (JSON exports from CIPP)
- Baseline standards configurations
- Tenant-specific standard overrides
- Compliance policy exports

### Export Process

1. In CIPP, navigate to **Templates → Standards Templates**
2. Select a template
3. Click **Export** (or copy JSON)
4. Save the file here with a descriptive name
5. **IMPORTANT**: Review and sanitize before committing
   - Remove any tenant-specific IDs
   - Remove sensitive data
   - Use placeholders for tenant-specific values

### Naming Convention

Use descriptive names:
- `baseline-security-standard.json` - Basic security baseline
- `enhanced-mfa-standard.json` - Enhanced MFA requirements
- `compliance-hipaa-standard.json` - HIPAA compliance settings
- `conditional-access-template.json` - CA policy template

## Templates Directory

Store reusable policy and configuration templates.

### What to Store

- Conditional Access policy templates
- Intune policy templates
- Exchange transport rule templates
- SharePoint policy templates
- Teams policy templates
- Group templates

### Subdirectories (suggested)

Create subdirectories for organization:
- `conditional-access/` - CA policies
- `intune/` - Intune device/app policies
- `exchange/` - Mail flow and transport rules
- `groups/` - Group templates
- `users/` - User creation templates

### Export from CIPP

1. Navigate to the relevant section (e.g., **Endpoint Manager → Policies**)
2. Select a policy to export
3. Click **Export Template**
4. Save here with descriptive name
5. Document the template purpose in comments or README

## Integrations Directory

Store integration configurations (credentials removed).

### What to Store

- Integration mapping configurations
- Field mapping templates
- Webhook URL templates (without actual URLs)
- Integration workflow documentation

### Security Notice

**NEVER commit**:
- API keys
- Passwords
- Webhook URLs (production)
- Tenant IDs (if sensitive)
- Client secrets
- Authentication tokens

Store only:
- Field mapping configurations
- Integration structure/format
- Documentation of setup
- Sanitized examples

### Example Structure

```json
{
  "integration": "HaloPSA",
  "field_mapping": {
    "cipp_field": "halo_field",
    "tenant_name": "client_name",
    "user_email": "contact_email"
  },
  "notes": "Production URL stored in CIPP portal"
}
```

## Best Practices

1. **Sanitize Before Committing**:
   - Remove all sensitive data
   - Use placeholders: `[TENANT_ID]`, `[API_KEY]`, etc.
   - Review JSON files for embedded secrets

2. **Use Descriptive Names**:
   - Include purpose in filename
   - Use kebab-case: `baseline-security-template.json`
   - Include version if applicable: `ca-policy-v2.json`

3. **Document Templates**:
   - Add a comment block in JSON files
   - Create a README in subdirectories
   - Note when the template was last updated

4. **Version Control**:
   - Don't overwrite existing templates
   - Create new versions instead
   - Keep history of template changes

5. **Test Before Using**:
   - Templates should be tested in a dev tenant first
   - Document any tenant-specific modifications needed
   - Note prerequisites (licenses, features, etc.)

## Template Documentation Format

When adding a template, include this information:

```markdown
# Template Name

**Purpose**: Brief description of what this configures

**Requirements**:
- Required licenses
- Prerequisites
- Dependencies

**Variables to Replace**:
- `[TENANT_ID]` - Target tenant ID
- `[GROUP_ID]` - Security group ID
- etc.

**Last Updated**: YYYY-MM-DD
**Tested On**: Tenant name or "Test tenant"
**CIPP Version**: Version this was exported from
```

## Syncing with CIPP

### Import Process

To import a template into CIPP:

1. Navigate to the appropriate section in CIPP
2. Click **Import Template** or **Add Template**
3. Copy the JSON from this repository
4. Paste into CIPP
5. Replace placeholder values with actual values
6. Test in a non-production tenant first
7. Deploy to production tenants

### Update Process

When updating templates:

1. Export latest version from CIPP
2. Sanitize the export
3. Update the file in this repository
4. Update the "Last Updated" date
5. Commit with descriptive message
6. Update `notes/changelog.md`

---

**Last Updated**: 2026-01-20

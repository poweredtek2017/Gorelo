# Integration Configurations

Store integration configurations and mappings (credentials removed).

## What Goes Here

- PSA integration field mappings (HaloPSA, ConnectWise, etc.)
- RMM integration configurations (NinjaOne, etc.)
- Documentation tool mappings (Hudu, IT Glue, etc.)
- Custom webhook configurations (structure only)
- Integration workflow documentation

## CRITICAL: Security Requirements

**NEVER COMMIT**:
- ❌ API keys or tokens
- ❌ Passwords or credentials
- ❌ Production webhook URLs
- ❌ Client secrets
- ❌ Authentication tokens
- ❌ Tenant IDs (if sensitive)

**DO COMMIT**:
- ✅ Field mapping structures
- ✅ Configuration templates (sanitized)
- ✅ Integration setup documentation
- ✅ Placeholder examples
- ✅ Workflow diagrams

## Example Structure

### Field Mapping Template

```json
{
  "integration_name": "HaloPSA",
  "integration_type": "PSA",
  "field_mappings": {
    "cipp_tenant_name": "halo_client_name",
    "cipp_tenant_domain": "halo_client_domain",
    "cipp_user_email": "halo_contact_email",
    "cipp_user_name": "halo_contact_name"
  },
  "sync_settings": {
    "sync_interval": "hourly",
    "sync_contacts": true,
    "sync_tickets": false,
    "create_tickets_for_alerts": true
  },
  "notes": [
    "API credentials stored in CIPP portal",
    "Production URL: [stored securely in CIPP]",
    "Test tenant URL: [stored securely in CIPP]"
  ]
}
```

### Integration Documentation Template

```markdown
# Integration Name: HaloPSA

**Type**: PSA (Professional Services Automation)
**Purpose**: Sync tenants, contacts, and create tickets for alerts

## Setup Process

1. Generate API key in HaloPSA admin panel
2. Add integration in CIPP → Integrations
3. Enter API credentials (stored in CIPP, not in this repo)
4. Configure field mappings (see mapping file)
5. Test connection
6. Enable sync

## Field Mappings

See: `halopsa-field-mapping.json`

## Sync Configuration

- **Sync Interval**: Hourly
- **Contacts**: Enabled
- **Tickets**: Create for critical alerts only

## Troubleshooting

Common issues and solutions...
```

## Organization

Organize by integration type:

```
integrations/
├── psa/
│   ├── halopsa/
│   │   ├── field-mapping.json
│   │   └── setup-guide.md
│   └── connectwise/
│       └── ...
├── rmm/
│   └── ninjaone/
│       └── ...
├── documentation/
│   └── hudu/
│       └── ...
└── custom-webhooks/
    └── ...
```

## Tenant Mapping

If you maintain tenant-to-integration mappings, sanitize them:

```json
{
  "tenant_mappings": [
    {
      "cipp_tenant_id": "[REDACTED]",
      "cipp_tenant_name": "Client A",
      "halo_client_id": "[STORED_IN_CIPP]",
      "sync_enabled": true
    },
    {
      "cipp_tenant_id": "[REDACTED]",
      "cipp_tenant_name": "Client B",
      "halo_client_id": "[STORED_IN_CIPP]",
      "sync_enabled": true
    }
  ],
  "note": "Actual IDs stored in CIPP portal, not in version control"
}
```

## Webhook Templates

Store webhook structure, not URLs:

```json
{
  "webhook_type": "Slack Alert",
  "event_triggers": [
    "security_alert",
    "compliance_violation",
    "tenant_sync_failure"
  ],
  "message_format": {
    "username": "CIPP Alerts",
    "icon_emoji": ":warning:",
    "text": "Alert: ${alert_type}",
    "attachments": [
      {
        "color": "${severity_color}",
        "fields": [
          {"title": "Tenant", "value": "${tenant_name}"},
          {"title": "Details", "value": "${alert_details}"}
        ]
      }
    ]
  },
  "actual_webhook_url": "[STORED IN CIPP PORTAL]"
}
```

## Before Committing

Checklist for all integration files:

- [ ] No API keys or tokens
- [ ] No passwords
- [ ] No production URLs
- [ ] No sensitive tenant IDs
- [ ] No client secrets
- [ ] Placeholders are clearly marked
- [ ] Documentation explains what's redacted
- [ ] Setup process is documented

---

**Note**: This directory is currently empty. Add integration configurations after setting them up in CIPP.

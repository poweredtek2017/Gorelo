# Policy and Configuration Templates

Store reusable policy templates exported from CIPP.

## What Goes Here

- Conditional Access policy templates
- Intune device and app policy templates
- Exchange transport rule templates
- SharePoint policy templates
- Teams policy templates
- Group templates
- User creation templates

## Suggested Organization

Create subdirectories for different policy types:

```
templates/
├── conditional-access/    # CA policies
├── intune/               # Device and app policies
│   ├── device-config/
│   ├── app-config/
│   └── compliance/
├── exchange/             # Mail flow and transport rules
├── sharepoint/           # SharePoint policies
├── teams/                # Teams policies
├── groups/               # Group templates
└── users/                # User templates
```

## Export from CIPP

Depending on the template type:

### Conditional Access
1. Navigate to **AAD → Conditional Access Policies**
2. Click on a policy
3. Click **Export Template**
4. Save in `conditional-access/`

### Intune Policies
1. Navigate to **Endpoint Manager → Policies**
2. Select a policy
3. Click **Export**
4. Save in appropriate `intune/` subdirectory

### Exchange Rules
1. Navigate to **Email → Transport Rules**
2. Select a rule
3. Click **Export Template**
4. Save in `exchange/`

## Template Documentation

Each template should include a comment block:

```json
{
  "_comment": {
    "name": "Baseline Conditional Access - Require MFA",
    "description": "Requires MFA for all users",
    "requirements": ["Azure AD P1 or higher"],
    "variables": {
      "GROUP_ID": "Replace with your security group ID"
    },
    "last_updated": "2026-01-20",
    "tested_on": "Test tenant"
  },
  "policy": {
    ...
  }
}
```

## Security

**Before committing**:
- Remove tenant-specific IDs
- Remove group/user GUIDs (use placeholders)
- Document what needs to be replaced
- Test import process with placeholders

---

**Note**: This directory is currently empty. Add templates as you create and export them from CIPP.

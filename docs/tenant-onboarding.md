# Tenant Onboarding Guide

This guide outlines the process for adding and configuring new Microsoft 365 tenants in CIPP.

## Prerequisites

- SAM (Secure Application Model) configured in CIPP
- Global Administrator access to the target tenant
- GDAP (Granular Delegated Admin Privileges) relationship established (recommended)

## Onboarding Process Overview

1. Establish GDAP relationship (recommended) OR obtain tenant consent
2. Add tenant to CIPP
3. Configure tenant-specific settings
4. Apply standards and baselines
5. Set up monitoring and alerting
6. Verify tenant synchronization

## Step 1: Establish GDAP Relationship

GDAP is Microsoft's recommended approach for partner access to customer tenants.

### Why GDAP?

- More secure than traditional DAP (Delegated Admin Privileges)
- Granular permission control
- Time-limited access
- Better audit trail
- Aligns with Microsoft's security requirements

### Setting Up GDAP

1. In Microsoft Partner Center:
   - Navigate to **Customers**
   - Select the customer tenant
   - Go to **Admin relationships**
   - Click **Request a reseller relationship**

2. Send the GDAP invite link to the customer's Global Admin

3. Customer accepts the relationship request

4. Configure GDAP roles in CIPP:
   - Navigate to **Tenants → GDAP Management**
   - Select the customer tenant
   - Assign appropriate Azure AD roles
   - Apply the GDAP configuration

### Recommended GDAP Role Template

Create a standard GDAP role template with:
- **Exchange Administrator** - Email management
- **Intune Administrator** - Device management
- **Security Administrator** - Security monitoring
- **User Administrator** - User management
- **Helpdesk Administrator** - Password resets
- **Conditional Access Administrator** - CA policies

**Avoid**: Global Administrator role (use only when absolutely necessary)

## Step 2: Add Tenant to CIPP

### Via CIPP Portal

1. Navigate to **Tenants → Add Tenant**

2. Enter tenant information:
   - **Default Domain**: contoso.onmicrosoft.com
   - **Display Name**: Contoso Inc.
   - **Customer Reference**: (optional, for your internal tracking)

3. Click **Add Tenant**

4. Complete the consent process:
   - You'll be redirected to Microsoft login
   - Sign in with Global Admin credentials
   - Review and accept the permissions requested
   - You'll be redirected back to CIPP

5. Wait for initial synchronization (can take 5-10 minutes)

### Via Tenant Onboarding Wizard

Alternatively, use the built-in wizard:

1. Navigate to **Tenants → Tenant Onboarding Wizard**
2. Follow the step-by-step guided process
3. The wizard will help you:
   - Add the tenant
   - Apply initial standards
   - Configure alerts
   - Set up integrations

## Step 3: Configure Tenant-Specific Settings

After the tenant is added, configure tenant-specific settings.

### Tenant Settings Checklist

- [ ] **Display Name**: Friendly name for identification
- [ ] **Excluded from Standards**: Whether to exclude from global standards
- [ ] **Alert Recipients**: Tenant-specific alert email addresses
- [ ] **Custom Standards**: Any tenant-specific compliance requirements
- [ ] **Integration Mapping**: Map to PSA/RMM if applicable

### Configure Tenant Properties

1. Navigate to **Tenants → List Tenants**
2. Click on the tenant name
3. Go to the **Settings** tab
4. Update:
   - Customer information
   - Contact details
   - Alert preferences
   - Custom fields (if configured)

## Step 4: Apply Standards and Baselines

Apply your organization's security and compliance standards.

### Using Standard Templates

1. Navigate to **Tenants → Standards**
2. Select the tenant
3. Click **Apply Template**
4. Choose from:
   - **Basic Security Baseline**: Essential security settings
   - **Enhanced Security**: Advanced security controls
   - **Compliance**: Industry-specific compliance (HIPAA, etc.)
   - **Custom Template**: Your organization's template

### Individual Standards Application

If not using templates, apply standards individually:

1. Navigate to **Tenants → List Standards**
2. Select the tenant
3. Enable desired standards:
   - Authentication (MFA, legacy auth blocking)
   - Conditional Access policies
   - Security defaults
   - Mail flow rules
   - SharePoint external sharing
   - Teams settings

4. Configure thresholds and settings for each standard
5. Click **Apply Standards**

### Monitor Standards Compliance

1. Go to **Tenants → Standards Report**
2. View compliance status for all tenants
3. Address any non-compliant items
4. Schedule regular compliance reviews

## Step 5: Set Up Monitoring and Alerting

Configure monitoring to stay informed about tenant health.

### Configure Alerts

1. Navigate to **Tenants → Alerts**
2. Enable alerts for:
   - New user creation
   - Admin role changes
   - Failed login attempts (threshold)
   - License assignment changes
   - Security score changes
   - Conditional Access policy changes

### Integration with PSA/RMM

If using integrations:

1. Go to **CIPP → Integrations**
2. Select your PSA (HaloPSA, etc.)
3. Map the tenant to the correct customer in your PSA
4. Configure sync options:
   - Contact sync
   - Alert ticket creation
   - Automated documentation

## Step 6: Verify Tenant Synchronization

Confirm that CIPP is properly syncing with the tenant.

### Verification Steps

1. **Check Tenant Status**:
   - Navigate to **Tenants → List Tenants**
   - Verify status shows "Connected" (green)
   - Last sync time should be recent

2. **Review User List**:
   - Go to **Identity → Users**
   - Filter by the new tenant
   - Verify users are populated
   - Check user counts match expected

3. **Check License Information**:
   - Navigate to **Tenants → Licenses**
   - Verify license counts
   - Confirm license assignments are visible

4. **Test Permissions**:
   - Go to **CIPP → Settings → Permissions**
   - Run permission check for the new tenant
   - Resolve any missing permissions

### Common Sync Issues

**Tenant shows "Disconnected"**:
- Re-consent the application
- Check SAM token validity
- Verify GDAP relationship is active

**Users not syncing**:
- Wait 10-15 minutes for initial sync
- Check Graph API permissions
- Review API logs for errors

**Missing permissions**:
- Re-run consent flow
- Verify GDAP roles include necessary permissions
- Check admin consent was granted

## Step 7: Initial Tenant Assessment

Run an initial assessment to identify issues.

### Security Assessment

1. Navigate to **Security → Best Practice Analyzer**
2. Select the new tenant
3. Run the BPA scan
4. Review results:
   - Security recommendations
   - Compliance gaps
   - Configuration issues
5. Create remediation plan

### Baseline Report

1. Go to **Reports → Tenant Baseline**
2. Generate baseline report for the tenant
3. Document:
   - Current license usage
   - User count and distribution
   - Security posture
   - Compliance status
   - Any immediate concerns

## Step 8: Documentation

Document the tenant in your systems.

### Update Internal Documentation

- Add tenant to your tenant inventory
- Document customer contact information
- Note any special requirements or configurations
- Record baseline security score
- Add tenant to backup schedule (if applicable)

### CIPP Documentation

Update this repository:

1. Add tenant to tenant list in `config/`
2. Document any custom configurations
3. Note applied standards and templates
4. Update changelog in `notes/changelog.md`

## Ongoing Tenant Management

After onboarding, maintain the tenant:

- **Weekly**: Review alerts and compliance status
- **Monthly**: Run BPA scan and review recommendations
- **Quarterly**: Review standards and update as needed
- **Annually**: Full tenant assessment and optimization

## Offboarding Process

When removing a tenant:

1. Remove from CIPP tenant list
2. Revoke GDAP relationship
3. Remove application consent (if required)
4. Archive tenant documentation
5. Update internal systems

## Troubleshooting

See [Troubleshooting Guide](troubleshooting.md) for common issues and solutions.

## Templates and Scripts

Sample scripts for tenant onboarding are available in:
- `scripts/automation/tenant-onboarding/`

Standard templates are stored in:
- `config/templates/tenant-onboarding/`

---

**Last Updated**: 2026-01-20

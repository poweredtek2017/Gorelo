# CIPP Hosted Setup Guide

This guide walks through the initial setup and configuration of your hosted CIPP instance.

## Prerequisites

- [x] GitHub account (for sponsorship login)
- [x] CIPP Hosted subscription ($99/month via GitHub Sponsors)
- [ ] Access to CIPP Management Portal
- [ ] Microsoft 365 Global Admin access
- [ ] SAM (Secure Application Model) setup completed

## Step 1: Subscribe to CIPP Hosted

1. Visit the [GitHub Sponsors page](https://github.com/sponsors/KelvinTegelaar)
2. Select the $99/month hosted tier
3. Complete the sponsorship using your GitHub account
4. Wait for the confirmation email with portal access instructions

**Note**: If sponsoring with an organization GitHub account, email support@cipp.app with your personal GitHub username for portal access.

## Step 2: Access the Management Portal

1. Check your email for the CIPP management portal URL
2. Navigate to the portal URL
3. Log in using your GitHub credentials (the same account used for sponsorship)
4. You should see the CIPP management dashboard

**Portal URL**: (Add your portal URL here after receiving it)

## Step 3: Configure SAM (Secure Application Model)

The SAM setup is required to connect CIPP to your Microsoft 365 tenants securely.

### What is SAM?

SAM (Secure Application Model) is Microsoft's recommended way for partners to access customer tenants securely without storing passwords. It uses refresh tokens that can be revoked.

### SAM Setup Steps

1. In the CIPP portal, navigate to **CIPP → Settings → SAM Setup**
2. Follow the guided wizard to create the SAM application
3. The wizard will:
   - Create an Azure AD application in your partner tenant
   - Configure required API permissions
   - Generate and store secure refresh tokens
4. Grant admin consent for the required permissions
5. Complete the device code authentication flow

**Required Permissions** (automatically configured):
- Microsoft Graph
- Exchange Online
- Windows Azure Active Directory
- Office 365 Management APIs

### SAM Configuration Best Practices

- Use a dedicated admin account for SAM setup (not a personal account)
- Enable MFA on the SAM admin account
- Document the SAM application details in your secure documentation
- Review SAM token expiration regularly

## Step 4: Add Your First Tenant

Once SAM is configured, you can start adding tenants. See [Tenant Onboarding Guide](tenant-onboarding.md) for detailed steps.

1. Navigate to **Tenants → Add Tenant**
2. Enter the tenant domain (e.g., contoso.onmicrosoft.com)
3. Complete the consent process
4. Wait for tenant synchronization to complete

## Step 5: Configure Basic Settings

### General Settings

Navigate to **CIPP → Settings** and configure:

- **Notifications**: Email addresses for alerts and notifications
- **Branding**: Customize the portal with your company branding (optional)
- **Backup Settings**: Configure automatic backup schedule

### Notification Configuration

1. Go to **CIPP → Settings → Notifications**
2. Configure email alerts for:
   - Tenant sync failures
   - Standard compliance violations
   - Scheduled task failures
   - Security alerts
3. Add email addresses for your team members

### Integration Setup (Optional)

CIPP supports integrations with various PSA and RMM tools:

- **HaloPSA**: Ticket and contact sync
- **NinjaOne**: Device and contact management
- **Hudu**: Documentation sync
- **Gradient**: Security and compliance sync

See the [Integrations documentation](https://docs.cipp.app/user-documentation/tenant/integrations) for setup instructions.

## Step 6: Configure Standards (Recommended)

Standards help enforce security baselines across all your tenants.

### What are Standards?

Standards are pre-configured security and compliance settings that CIPP can automatically apply and monitor across your tenants.

### Recommended Initial Standards

1. Navigate to **Tenants → Standards**
2. Select "Apply Standards Template"
3. Consider enabling:
   - **Authentication**: MFA requirements, legacy auth blocking
   - **Security Defaults**: Enable security defaults for new tenants
   - **Conditional Access**: Basic CA policies
   - **Mail Settings**: Anti-spam and anti-malware baselines
   - **SharePoint**: External sharing restrictions

### Create a Custom Standards Template

1. Go to **Templates → Standards Templates**
2. Click "Add Template"
3. Select desired standards
4. Configure thresholds and settings
5. Save the template for reuse

## Step 7: Set Up Alerting

Configure alerts to stay informed about important events:

1. Navigate to **CIPP → Settings → Notifications**
2. Configure webhook alerts (optional):
   - Discord
   - Slack
   - Teams
   - Custom webhooks
3. Set up email alert rules
4. Test notifications to ensure delivery

## Step 8: Review Permissions

Verify that CIPP has the necessary permissions:

1. Go to **CIPP → Settings → Permissions**
2. Review the permission check results
3. Address any missing permissions
4. Re-run the permission check to verify

**Common Permission Issues**:
- Missing Graph API permissions
- Exchange Online access not granted
- Security & Compliance access missing

## Next Steps

After completing the initial setup:

1. ✅ Review the [Tenant Onboarding](tenant-onboarding.md) guide
2. ✅ Explore the [CIPP Documentation](https://docs.cipp.app/)
3. ✅ Join the CIPP Discord community for support
4. ✅ Review [Troubleshooting](troubleshooting.md) for common issues

## Security Checklist

- [ ] SAM admin account has MFA enabled
- [ ] Notification emails are configured
- [ ] Portal access is restricted to authorized team members
- [ ] GitHub account has strong password and 2FA
- [ ] SAM application details are documented securely
- [ ] Regular permission reviews are scheduled

## Support Resources

- **Official Docs**: https://docs.cipp.app/
- **Sponsor Quick Start**: https://docs.cipp.app/setup/resources/sponsor-quick-start
- **Support Email**: support@cipp.app
- **Discord Community**: Available via CIPP website

---

**Last Updated**: 2026-01-20

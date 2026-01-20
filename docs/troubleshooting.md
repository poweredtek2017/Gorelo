# CIPP Troubleshooting Guide

Common issues and solutions for hosted CIPP deployments.

## Table of Contents

- [Authentication & Access Issues](#authentication--access-issues)
- [Tenant Connection Problems](#tenant-connection-problems)
- [Permission Errors](#permission-errors)
- [Standards & Compliance Issues](#standards--compliance-issues)
- [Integration Problems](#integration-problems)
- [Performance & Sync Issues](#performance--sync-issues)
- [Alert & Notification Issues](#alert--notification-issues)

---

## Authentication & Access Issues

### Cannot Access CIPP Portal

**Symptoms**: Cannot log in to CIPP management portal

**Solutions**:

1. **Verify sponsorship is active**:
   - Check GitHub Sponsors subscription status
   - Ensure payment method is valid
   - Confirm subscription hasn't been cancelled

2. **Check GitHub account**:
   - Use the same GitHub account used for sponsorship
   - Cannot use organization accounts for login
   - If sponsored with org account, contact support@cipp.app

3. **Clear browser cache and cookies**:
   - Try incognito/private browsing mode
   - Test with a different browser
   - Disable browser extensions

4. **Verify portal URL**:
   - Check email for correct portal URL
   - Ensure no typos in the URL
   - Confirm you received the welcome email

### SAM Authentication Failures

**Symptoms**: "SAM token expired" or "Authentication failed" errors

**Solutions**:

1. **Refresh SAM tokens**:
   - Navigate to **CIPP → Settings → SAM Setup**
   - Click **Refresh Tokens**
   - Complete the device code flow again

2. **Re-consent the application**:
   - Go to Azure AD in your partner tenant
   - Find the CIPP SAM application
   - Remove and re-add if necessary
   - Grant admin consent again

3. **Check MFA status**:
   - Ensure SAM admin account has active MFA
   - Verify MFA method is working
   - Try alternative MFA method if available

---

## Tenant Connection Problems

### Tenant Shows "Disconnected" Status

**Symptoms**: Tenant status is red or shows as disconnected

**Solutions**:

1. **Re-consent the application**:
   - Navigate to **Tenants → List Tenants**
   - Click on the problematic tenant
   - Click **Re-consent**
   - Complete the consent flow as Global Admin

2. **Verify GDAP relationship**:
   - Check GDAP status in Partner Center
   - Ensure GDAP relationship is active
   - Verify required roles are assigned
   - Check if customer revoked access

3. **Check Graph API permissions**:
   - Go to **CIPP → Settings → Permissions**
   - Run permission check for the tenant
   - Address any missing permissions
   - Re-grant admin consent if needed

### Cannot Add New Tenant

**Symptoms**: Error when trying to add a tenant

**Solutions**:

1. **Verify SAM is configured**:
   - SAM must be set up before adding tenants
   - Check SAM status in settings
   - Refresh SAM tokens if expired

2. **Check tenant domain format**:
   - Use the .onmicrosoft.com domain
   - Example: contoso.onmicrosoft.com (correct)
   - Example: contoso.com (may not work)

3. **Ensure Global Admin access**:
   - Must consent as Global Administrator
   - Regular admin roles won't work
   - Verify account has Global Admin role

4. **Review consent permissions**:
   - Don't uncheck any requested permissions
   - All permissions are required for full functionality
   - Partial consent will cause issues

---

## Permission Errors

### "Insufficient Permissions" Errors

**Symptoms**: Actions fail with permission errors

**Solutions**:

1. **Run permission check**:
   - Navigate to **CIPP → Settings → Permissions**
   - Click **Check Permissions**
   - Review the results for missing permissions

2. **Grant missing permissions**:
   - If permissions are missing:
     - Go to Azure AD → Enterprise Applications
     - Find the CIPP application
     - Review and grant missing API permissions
     - Click **Grant admin consent**

3. **Verify GDAP roles**:
   - Check GDAP relationship includes necessary roles
   - Common required roles:
     - Exchange Administrator
     - Intune Administrator
     - Security Administrator
     - User Administrator

4. **Check license requirements**:
   - Some features require specific licenses
   - Intune features need Intune licenses
   - Defender features need Defender licenses

### API Throttling Errors

**Symptoms**: "Rate limit exceeded" or "Throttling" errors

**Solutions**:

1. **Wait and retry**:
   - Microsoft throttles excessive API calls
   - Wait 15-30 minutes before retrying
   - Avoid bulk operations during peak hours

2. **Reduce concurrent operations**:
   - Don't run multiple bulk operations simultaneously
   - Schedule large tasks during off-peak hours
   - Break large operations into smaller batches

3. **Check scheduled tasks**:
   - Review scheduled tasks for conflicts
   - Adjust task schedules to spread load
   - Disable unnecessary recurring tasks

---

## Standards & Compliance Issues

### Standards Not Applying

**Symptoms**: Standards show as "pending" or "failed"

**Solutions**:

1. **Check permission requirements**:
   - Each standard has specific permission needs
   - Review failed standard error messages
   - Grant necessary permissions

2. **Review tenant exclusions**:
   - Check if tenant is excluded from standards
   - Navigate to **Tenants → List Tenants**
   - Verify "Excluded from Standards" is not checked

3. **Manual remediation**:
   - Some standards may conflict with existing settings
   - Review the specific standard requirements
   - Manually configure if automated application fails

4. **Check license availability**:
   - Some standards require specific licenses
   - Example: Conditional Access needs Azure AD P1/P2
   - Verify tenant has required licenses

### False Compliance Violations

**Symptoms**: Standards show as non-compliant but settings are correct

**Solutions**:

1. **Force sync**:
   - Navigate to the tenant
   - Click **Force Sync**
   - Wait for sync to complete
   - Re-check compliance status

2. **Review standard thresholds**:
   - Check if thresholds are configured correctly
   - Some standards have configurable values
   - Adjust thresholds to match your requirements

3. **Check standard definition**:
   - Standard may have been updated
   - Review what the standard checks for
   - Confirm your configuration actually matches

---

## Integration Problems

### PSA Integration Not Syncing

**Symptoms**: Data not syncing to PSA (HaloPSA, etc.)

**Solutions**:

1. **Verify integration credentials**:
   - Navigate to **CIPP → Integrations**
   - Select your PSA
   - Click **Test Connection**
   - Update credentials if test fails

2. **Check tenant mapping**:
   - Ensure tenants are mapped to correct PSA customers
   - Go to integration settings
   - Review and update tenant mappings

3. **Review sync logs**:
   - Check integration sync logs for errors
   - Navigate to **CIPP → Logs**
   - Filter by integration name
   - Address specific errors shown

4. **Verify API access**:
   - Confirm PSA API is accessible
   - Check if PSA API keys are valid
   - Verify no IP restrictions blocking CIPP

### Webhook Alerts Not Working

**Symptoms**: Discord/Slack/Teams webhooks not receiving alerts

**Solutions**:

1. **Test webhook URL**:
   - Use curl or Postman to test webhook manually
   - Verify URL is correct and accessible
   - Check for typos in the URL

2. **Check alert configuration**:
   - Navigate to **CIPP → Settings → Notifications**
   - Verify webhook is enabled
   - Confirm alert types are selected

3. **Review webhook format**:
   - Different platforms have different formats
   - Ensure using correct format for your platform
   - Check CIPP documentation for examples

---

## Performance & Sync Issues

### Slow Portal Performance

**Symptoms**: CIPP portal is slow or unresponsive

**Solutions**:

1. **Clear browser cache**:
   - Clear cache and cookies
   - Try a different browser
   - Disable browser extensions

2. **Check during off-peak hours**:
   - Performance may vary during peak times
   - Try accessing during different times
   - Report persistent issues to support

3. **Reduce data displayed**:
   - Use filters to limit results
   - Avoid loading large tenant lists without filters
   - Page through results instead of loading all

### Tenant Data Not Updating

**Symptoms**: Tenant data is stale or not refreshing

**Solutions**:

1. **Force tenant sync**:
   - Navigate to **Tenants → List Tenants**
   - Select the tenant
   - Click **Force Sync**
   - Wait 5-10 minutes for completion

2. **Check last sync time**:
   - Review when tenant last successfully synced
   - If sync hasn't run recently, there may be an issue
   - Check logs for sync errors

3. **Verify connectivity**:
   - Ensure tenant is still connected
   - Check GDAP relationship status
   - Re-consent if necessary

---

## Alert & Notification Issues

### Not Receiving Email Alerts

**Symptoms**: Expected alerts not arriving via email

**Solutions**:

1. **Check email addresses**:
   - Navigate to **CIPP → Settings → Notifications**
   - Verify email addresses are correct
   - Remove and re-add if necessary

2. **Check spam folder**:
   - Alerts may be marked as spam
   - Add CIPP sender to safe senders list
   - Configure email filtering rules

3. **Verify alert rules**:
   - Check that alert rules are enabled
   - Review alert conditions and thresholds
   - Test with a manual alert trigger

4. **Check alert delivery status**:
   - Navigate to **CIPP → Logs**
   - Filter for notification logs
   - Look for delivery failures

### Too Many Alerts

**Symptoms**: Alert overload, getting too many notifications

**Solutions**:

1. **Adjust alert thresholds**:
   - Increase thresholds for noisy alerts
   - Example: Failed logins threshold
   - Focus on critical alerts only

2. **Disable non-critical alerts**:
   - Review all enabled alerts
   - Disable alerts that aren't actionable
   - Group similar alerts if possible

3. **Use alert aggregation**:
   - Configure daily/weekly summaries
   - Instead of real-time alerts for everything
   - Keep real-time for critical issues only

---

## Getting Additional Help

If these solutions don't resolve your issue:

1. **Check Official Documentation**:
   - https://docs.cipp.app/
   - Search for your specific error message
   - Review relevant feature documentation

2. **Contact CIPP Support**:
   - Email: support@cipp.app
   - Include:
     - Detailed description of the issue
     - Steps to reproduce
     - Error messages or screenshots
     - Tenant ID (if tenant-specific)

3. **Join Discord Community**:
   - Active community support
   - Other CIPP users may have faced similar issues
   - CyberDrain team monitors the channel

4. **Check for Updates**:
   - Hosted version auto-updates
   - Check if your issue was addressed in recent updates
   - Review release notes

## Logging and Diagnostics

### Useful Log Locations

1. **CIPP Logs**:
   - Navigate to **CIPP → Logs**
   - Filter by date, tenant, or type
   - Download logs for support tickets

2. **Standards Execution Logs**:
   - **Tenants → Standards Log**
   - Shows standard application results
   - Helpful for compliance troubleshooting

3. **Scheduled Task Logs**:
   - **CIPP → Scheduler**
   - View task execution history
   - Check for failed tasks

### Diagnostic Information to Collect

When contacting support, gather:

- Error messages (exact text)
- Screenshots of the issue
- Tenant ID (if applicable)
- Steps to reproduce
- Logs from the time of issue
- Browser and version (for portal issues)

---

**Last Updated**: 2026-01-20

*For urgent issues with your hosted deployment, always contact support@cipp.app directly.*

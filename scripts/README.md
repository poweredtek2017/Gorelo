# Scripts Directory

Custom automation and reporting scripts for CIPP management.

## Directory Structure

```
scripts/
├── README.md                 # This file
├── automation/               # Automation scripts (PowerShell, Python, etc.)
└── reporting/                # Custom reporting scripts
```

## Purpose

This directory contains custom scripts that extend or automate CIPP functionality beyond what's available in the portal.

## Script Categories

### Automation Scripts

Scripts that automate repetitive tasks or workflows.

**Examples**:
- Bulk tenant onboarding
- Automated standards application
- Scheduled compliance checks
- User provisioning automation
- License assignment automation
- Backup and export automation

**Location**: `automation/`

### Reporting Scripts

Scripts that generate custom reports or extract data from CIPP.

**Examples**:
- Executive summary reports
- Custom compliance reports
- License utilization reports
- Security posture reports
- Tenant health dashboards
- Cost analysis reports

**Location**: `reporting/`

## Script Requirements

All scripts should follow these guidelines:

### 1. Documentation

Each script must include:

```powershell
<#
.SYNOPSIS
    Brief description of what the script does

.DESCRIPTION
    Detailed description of the script's functionality,
    what it automates, and when to use it.

.PARAMETER ParameterName
    Description of each parameter

.EXAMPLE
    PS> .\ScriptName.ps1 -Parameter Value
    Description of what this example does

.NOTES
    Author: Your Name
    Created: YYYY-MM-DD
    Modified: YYYY-MM-DD
    Version: 1.0

    Requirements:
    - PowerShell 7.0+
    - CIPP API access
    - Specific modules (list them)

.LINK
    Related documentation or resources
#>
```

### 2. Security

Scripts must:
- **Never hardcode credentials** - Use secure credential storage
- **Never commit API keys** - Use environment variables or parameter input
- **Never commit tenant IDs** (if sensitive) - Use parameters
- **Include error handling** - Use try/catch blocks
- **Log actions** - Maintain audit trail
- **Validate input** - Check parameters before execution

### 3. Error Handling

Include proper error handling:

```powershell
try {
    # Script logic here
}
catch {
    Write-Error "Error: $($_.Exception.Message)"
    # Log error
    # Send alert if critical
    exit 1
}
```

### 4. Logging

Implement logging for audit and troubleshooting:

```powershell
$LogFile = "logs/script-name-$(Get-Date -Format 'yyyyMMdd').log"

function Write-Log {
    param($Message)
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    "$Timestamp - $Message" | Out-File $LogFile -Append
}
```

## Using CIPP API

Scripts interacting with CIPP should use the API properly.

### Authentication

Never hardcode credentials. Use secure methods:

```powershell
# Option 1: Parameter input
param(
    [Parameter(Mandatory=$true)]
    [string]$ApiKey
)

# Option 2: Environment variable
$ApiKey = $env:CIPP_API_KEY

# Option 3: Secure credential storage
$Cred = Get-Credential
```

### API Calls

Example API interaction:

```powershell
$Headers = @{
    'x-api-key' = $ApiKey
    'Content-Type' = 'application/json'
}

$Uri = "https://your-cipp-portal.com/api/ListTenants"

try {
    $Response = Invoke-RestMethod -Uri $Uri -Headers $Headers -Method Get
    Write-Log "Successfully retrieved tenant list"
}
catch {
    Write-Error "API call failed: $($_.Exception.Message)"
    exit 1
}
```

## Script Naming Conventions

Use descriptive, consistent naming:

### PowerShell Scripts
- `Verb-Noun.ps1` format (following PowerShell conventions)
- Examples:
  - `Get-TenantCompliance.ps1`
  - `Set-BulkStandards.ps1`
  - `Export-CIPPReport.ps1`

### Python Scripts
- `snake_case.py` format
- Examples:
  - `generate_compliance_report.py`
  - `sync_tenant_data.py`

### Bash Scripts
- `kebab-case.sh` format
- Examples:
  - `backup-cipp-config.sh`
  - `bulk-tenant-check.sh`

## Directory Organization

Organize scripts by function:

```
scripts/
├── automation/
│   ├── tenant-management/
│   │   ├── Add-BulkTenants.ps1
│   │   └── Remove-InactiveTenants.ps1
│   ├── standards/
│   │   ├── Apply-SecurityBaseline.ps1
│   │   └── Check-StandardCompliance.ps1
│   └── users/
│       ├── New-BulkUsers.ps1
│       └── Set-OffboardUser.ps1
└── reporting/
    ├── compliance/
    │   ├── Get-ComplianceReport.ps1
    │   └── Export-StandardsStatus.ps1
    └── licensing/
        ├── Get-LicenseUtilization.ps1
        └── Export-LicenseCosts.ps1
```

## Testing Scripts

Before deploying scripts:

1. **Test in a safe environment**:
   - Use a test tenant first
   - Never test on production initially
   - Verify results before wider deployment

2. **Validate output**:
   - Check that results match expectations
   - Verify no unintended changes
   - Review logs for errors

3. **Test error handling**:
   - Test with invalid input
   - Test with API failures
   - Verify script fails gracefully

## Scheduling Scripts

For automated execution:

### Windows Task Scheduler

```powershell
# Example scheduled task creation
$Action = New-ScheduledTaskAction -Execute "PowerShell.exe" `
    -Argument "-File C:\Scripts\Get-Compliance.ps1"

$Trigger = New-ScheduledTaskTrigger -Daily -At 9am

Register-ScheduledTask -TaskName "CIPP Compliance Check" `
    -Action $Action -Trigger $Trigger
```

### Linux Cron

```bash
# Edit crontab
crontab -e

# Run daily at 9 AM
0 9 * * * /usr/bin/pwsh /scripts/compliance-check.ps1 >> /var/log/cipp-scripts.log 2>&1
```

### CIPP Built-in Scheduler

For tasks that should run within CIPP:
- Use CIPP's built-in scheduler when possible
- Configure in **CIPP → Scheduler**
- Avoid external scheduling if CIPP can handle it

## Script Examples

See individual subdirectories for example scripts:
- `automation/examples/` - Example automation scripts
- `reporting/examples/` - Example reporting scripts

## Contributing Scripts

When adding new scripts:

1. **Follow the guidelines** in this README
2. **Document thoroughly** - Future you will thank you
3. **Test completely** - Verify in non-production first
4. **Update changelog** - Note the addition in `notes/changelog.md`
5. **Create examples** - Include usage examples in comments
6. **Commit with context** - Descriptive commit message

## Common Script Patterns

### Pattern: Bulk Tenant Operation

```powershell
# Get all tenants
$Tenants = Get-CIPPTenants -ApiKey $ApiKey

foreach ($Tenant in $Tenants) {
    try {
        Write-Log "Processing tenant: $($Tenant.displayName)"

        # Your operation here

        Write-Log "Success: $($Tenant.displayName)"
    }
    catch {
        Write-Log "ERROR - $($Tenant.displayName): $($_.Exception.Message)"
        # Continue with next tenant
    }
}
```

### Pattern: Report Generation

```powershell
# Collect data
$Data = Get-CIPPData -ApiKey $ApiKey

# Process data
$Report = $Data | Select-Object Property1, Property2 |
    Where-Object { $_.Property1 -eq "Value" }

# Export report
$Report | Export-Csv "reports/report-$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation

# Send notification
Send-EmailReport -Report $Report -Recipients "team@company.com"
```

## Security Reminders

- ✅ Use parameters or environment variables for credentials
- ✅ Validate all input
- ✅ Log all actions
- ✅ Handle errors gracefully
- ❌ Never commit credentials
- ❌ Never hardcode API keys
- ❌ Never skip error handling
- ❌ Never skip testing

---

**Last Updated**: 2026-01-20

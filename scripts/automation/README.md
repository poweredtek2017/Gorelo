# Automation Scripts

Scripts that automate repetitive CIPP tasks and workflows.

## What Goes Here

Automation scripts for:
- Bulk tenant operations
- Standards application and monitoring
- User provisioning and lifecycle management
- License assignment automation
- Scheduled compliance checks
- Backup and export operations
- Bulk policy deployment

## Script Categories

Consider organizing by function:

```
automation/
├── tenant-management/
│   ├── Add-BulkTenants.ps1
│   ├── Export-TenantList.ps1
│   └── Remove-InactiveTenants.ps1
├── standards/
│   ├── Apply-SecurityBaseline.ps1
│   ├── Check-StandardCompliance.ps1
│   └── Export-ComplianceStatus.ps1
├── users/
│   ├── New-BulkUsers.ps1
│   ├── Set-OffboardUser.ps1
│   └── Update-UserLicenses.ps1
├── licensing/
│   ├── Optimize-LicenseAssignment.ps1
│   └── Report-UnusedLicenses.ps1
└── backup/
    ├── Export-CIPPConfiguration.ps1
    └── Backup-TenantSettings.ps1
```

## Script Template

Use this template for new scripts:

```powershell
<#
.SYNOPSIS
    Brief description of what the script does

.DESCRIPTION
    Detailed description of the script's functionality.
    Explain what it automates and when to use it.

.PARAMETER ApiKey
    CIPP API key for authentication
    Can also be provided via $env:CIPP_API_KEY

.PARAMETER TenantFilter
    Filter tenants (optional)
    Examples: "All", "ClientA", or specific tenant ID

.EXAMPLE
    PS> .\ScriptName.ps1 -ApiKey "your-api-key"
    Description of what this example does

.EXAMPLE
    PS> $env:CIPP_API_KEY = "your-api-key"
    PS> .\ScriptName.ps1 -TenantFilter "ClientA"
    Example using environment variable

.NOTES
    Author: Your Name
    Created: 2026-01-20
    Modified: 2026-01-20
    Version: 1.0

    Requirements:
    - PowerShell 7.0 or higher
    - CIPP API access
    - [Any required modules]

    API Permissions Required:
    - [List required permissions]

.LINK
    https://docs.cipp.app/
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory=$false)]
    [string]$ApiKey = $env:CIPP_API_KEY,

    [Parameter(Mandatory=$false)]
    [string]$TenantFilter = "All"
)

# Script configuration
$ErrorActionPreference = "Stop"
$LogFile = "logs/scriptname-$(Get-Date -Format 'yyyyMMdd-HHmmss').log"

# Functions
function Write-Log {
    param(
        [string]$Message,
        [ValidateSet('INFO','WARNING','ERROR')]
        [string]$Level = 'INFO'
    )

    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    $LogMessage = "$Timestamp [$Level] $Message"

    Write-Host $LogMessage
    $LogMessage | Out-File $LogFile -Append
}

function Get-CIPPTenants {
    param([string]$ApiKey)

    $Headers = @{
        'x-api-key' = $ApiKey
        'Content-Type' = 'application/json'
    }

    try {
        $Response = Invoke-RestMethod `
            -Uri "https://your-portal.com/api/ListTenants" `
            -Headers $Headers `
            -Method Get

        return $Response
    }
    catch {
        Write-Log "Failed to get tenants: $($_.Exception.Message)" -Level ERROR
        throw
    }
}

# Main script logic
try {
    Write-Log "Starting script execution"

    # Validate API key
    if (-not $ApiKey) {
        throw "API key not provided. Use -ApiKey parameter or set CIPP_API_KEY environment variable"
    }

    # Your automation logic here

    Write-Log "Script completed successfully"
}
catch {
    Write-Log "Script failed: $($_.Exception.Message)" -Level ERROR
    exit 1
}
```

## Common Automation Patterns

### Pattern 1: Bulk Tenant Operation

```powershell
# Get all tenants (or filtered)
$Tenants = Get-CIPPTenants -ApiKey $ApiKey

if ($TenantFilter -ne "All") {
    $Tenants = $Tenants | Where-Object { $_.displayName -like "*$TenantFilter*" }
}

foreach ($Tenant in $Tenants) {
    try {
        Write-Log "Processing: $($Tenant.displayName)"

        # Your operation here
        # Example: Apply standard, create user, etc.

        Write-Log "Success: $($Tenant.displayName)"
    }
    catch {
        Write-Log "Failed for $($Tenant.displayName): $($_.Exception.Message)" -Level ERROR
        # Continue with next tenant
        continue
    }
}
```

### Pattern 2: Scheduled Compliance Check

```powershell
# Get compliance status
$ComplianceResults = Get-CIPPStandards -ApiKey $ApiKey

# Filter for non-compliant
$NonCompliant = $ComplianceResults | Where-Object { $_.Status -ne "Compliant" }

if ($NonCompliant.Count -gt 0) {
    Write-Log "Found $($NonCompliant.Count) non-compliant items" -Level WARNING

    # Send alert
    Send-AlertEmail -Issues $NonCompliant -Recipients "admin@company.com"
}
else {
    Write-Log "All tenants compliant"
}
```

### Pattern 3: User Lifecycle Automation

```powershell
# Example: Offboard user
param(
    [Parameter(Mandatory=$true)]
    [string]$UserEmail,

    [Parameter(Mandatory=$true)]
    [string]$TenantId
)

# Offboarding steps
$Steps = @(
    @{ Action = "Convert to shared mailbox"; Function = { Convert-ToSharedMailbox } },
    @{ Action = "Remove licenses"; Function = { Remove-UserLicenses } },
    @{ Action = "Disable account"; Function = { Disable-UserAccount } },
    @{ Action = "Remove from groups"; Function = { Remove-GroupMemberships } },
    @{ Action = "Set out of office"; Function = { Set-OutOfOffice } }
)

foreach ($Step in $Steps) {
    try {
        Write-Log "Executing: $($Step.Action)"
        & $Step.Function
        Write-Log "Completed: $($Step.Action)"
    }
    catch {
        Write-Log "Failed: $($Step.Action) - $($_.Exception.Message)" -Level ERROR
        # Decide whether to continue or stop
    }
}
```

## Best Practices

### Error Handling

Always use try/catch blocks:

```powershell
try {
    # Your code
}
catch {
    Write-Log "Error: $($_.Exception.Message)" -Level ERROR

    # Decide on failure action:
    # - Continue with next item
    # - Retry
    # - Alert and exit
    # - Rollback changes
}
```

### Logging

Log all important actions:

```powershell
Write-Log "Starting operation for tenant: $TenantName"
Write-Log "Applied standard: $StandardName"
Write-Log "Created 5 users successfully"
Write-Log "Warning: License limit approaching" -Level WARNING
Write-Log "Error: Failed to connect to API" -Level ERROR
```

### Testing

Before deploying automation:

1. **Test with a single tenant**
2. **Use WhatIf parameter** (if implementing)
3. **Verify in test environment**
4. **Review logs**
5. **Deploy to production gradually**

### Scheduling

For scheduled execution:

```powershell
# Windows Task Scheduler
$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-File C:\Scripts\Automation.ps1 -ApiKey $ApiKey"

$Trigger = New-ScheduledTaskTrigger -Daily -At 2am

Register-ScheduledTask `
    -TaskName "CIPP Daily Compliance Check" `
    -Action $Action `
    -Trigger $Trigger `
    -User "SYSTEM"
```

## Security Reminders

- ✅ Never hardcode API keys
- ✅ Use environment variables or secure parameter input
- ✅ Log all changes for audit
- ✅ Implement proper error handling
- ✅ Validate all input parameters
- ❌ Never commit credentials to git
- ❌ Never skip testing
- ❌ Don't run untested scripts on all tenants

## Example Scripts

Starter examples will be added to `automation/examples/` as they're created.

---

**Note**: This directory is currently empty. Add your automation scripts as you develop them.

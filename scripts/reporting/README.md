# Reporting Scripts

Custom scripts for generating reports and extracting data from CIPP.

## What Goes Here

Scripts that generate:
- Executive summary reports
- Custom compliance reports
- License utilization reports
- Security posture dashboards
- Tenant health reports
- Cost analysis and optimization reports
- User activity reports
- Custom KPI dashboards

## Script Categories

Consider organizing by report type:

```
reporting/
├── compliance/
│   ├── Get-ComplianceReport.ps1
│   ├── Export-StandardsStatus.ps1
│   └── Generate-BPAReport.ps1
├── licensing/
│   ├── Get-LicenseUtilization.ps1
│   ├── Export-LicenseCosts.ps1
│   └── Find-UnusedLicenses.ps1
├── security/
│   ├── Get-SecurityPosture.ps1
│   ├── Export-ConditionalAccessReport.ps1
│   └── Get-SecureScoreTrends.ps1
├── executive/
│   ├── Generate-ExecutiveSummary.ps1
│   ├── Create-MonthlyReport.ps1
│   └── Export-TenantOverview.ps1
└── custom/
    └── [Your custom reports]
```

## Report Script Template

```powershell
<#
.SYNOPSIS
    Generates [Report Name] from CIPP data

.DESCRIPTION
    Detailed description of what data is collected,
    how it's processed, and what the output includes.

.PARAMETER ApiKey
    CIPP API key for authentication

.PARAMETER TenantFilter
    Filter to specific tenant(s) (optional)
    Default: All tenants

.PARAMETER OutputFormat
    Output format: CSV, JSON, HTML, Excel
    Default: CSV

.PARAMETER OutputPath
    Path to save the report
    Default: reports/[report-name]-[date].csv

.PARAMETER EmailReport
    Send report via email after generation

.PARAMETER EmailTo
    Email recipient(s) for the report

.EXAMPLE
    PS> .\Get-ComplianceReport.ps1 -ApiKey $Key -OutputFormat HTML
    Generates HTML compliance report for all tenants

.EXAMPLE
    PS> .\Get-ComplianceReport.ps1 -EmailReport -EmailTo "admin@company.com"
    Generates report and emails it to specified recipient

.NOTES
    Author: Your Name
    Created: 2026-01-20
    Version: 1.0

    Requirements:
    - PowerShell 7.0+
    - ImportExcel module (for Excel output)
    - CIPP API access

.LINK
    https://docs.cipp.app/
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory=$false)]
    [string]$ApiKey = $env:CIPP_API_KEY,

    [Parameter(Mandatory=$false)]
    [string]$TenantFilter = "All",

    [Parameter(Mandatory=$false)]
    [ValidateSet('CSV','JSON','HTML','Excel')]
    [string]$OutputFormat = 'CSV',

    [Parameter(Mandatory=$false)]
    [string]$OutputPath,

    [Parameter(Mandatory=$false)]
    [switch]$EmailReport,

    [Parameter(Mandatory=$false)]
    [string[]]$EmailTo
)

# Configuration
$ErrorActionPreference = "Stop"
$LogFile = "logs/reports-$(Get-Date -Format 'yyyyMMdd').log"

if (-not $OutputPath) {
    $OutputPath = "reports/report-$(Get-Date -Format 'yyyyMMdd-HHmmss').$($OutputFormat.ToLower())"
}

# Functions
function Write-Log {
    param([string]$Message, [string]$Level = 'INFO')
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    "$Timestamp [$Level] $Message" | Tee-Object -FilePath $LogFile -Append | Write-Host
}

function Get-CIPPData {
    param([string]$ApiKey, [string]$Endpoint)

    $Headers = @{
        'x-api-key' = $ApiKey
        'Content-Type' = 'application/json'
    }

    try {
        $Response = Invoke-RestMethod `
            -Uri "https://your-portal.com/api/$Endpoint" `
            -Headers $Headers `
            -Method Get
        return $Response
    }
    catch {
        Write-Log "API call failed: $($_.Exception.Message)" -Level ERROR
        throw
    }
}

function Export-Report {
    param(
        [object[]]$Data,
        [string]$Format,
        [string]$Path
    )

    switch ($Format) {
        'CSV' {
            $Data | Export-Csv -Path $Path -NoTypeInformation
        }
        'JSON' {
            $Data | ConvertTo-Json -Depth 10 | Out-File $Path
        }
        'HTML' {
            $Data | ConvertTo-Html | Out-File $Path
        }
        'Excel' {
            # Requires ImportExcel module
            $Data | Export-Excel -Path $Path -AutoSize -TableName "Report"
        }
    }

    Write-Log "Report saved to: $Path"
}

# Main script
try {
    Write-Log "Starting report generation"

    # Collect data from CIPP
    Write-Log "Collecting data from CIPP..."
    $RawData = Get-CIPPData -ApiKey $ApiKey -Endpoint "YourEndpoint"

    # Process and format data
    Write-Log "Processing data..."
    $ProcessedData = $RawData | Select-Object Property1, Property2 | Where-Object { $_.Property1 -ne $null }

    # Export report
    Export-Report -Data $ProcessedData -Format $OutputFormat -Path $OutputPath

    # Email if requested
    if ($EmailReport) {
        Send-EmailReport -Path $OutputPath -Recipients $EmailTo
        Write-Log "Report emailed to: $($EmailTo -join ', ')"
    }

    Write-Log "Report generation completed successfully"
}
catch {
    Write-Log "Report generation failed: $($_.Exception.Message)" -Level ERROR
    exit 1
}
```

## Common Report Patterns

### Pattern 1: Multi-Tenant Summary Report

```powershell
# Collect data from all tenants
$AllTenants = Get-CIPPTenants -ApiKey $ApiKey

$Report = foreach ($Tenant in $AllTenants) {
    try {
        # Get tenant-specific data
        $Users = Get-TenantUsers -TenantId $Tenant.id
        $Licenses = Get-TenantLicenses -TenantId $Tenant.id

        # Build report object
        [PSCustomObject]@{
            TenantName = $Tenant.displayName
            Domain = $Tenant.defaultDomainName
            UserCount = $Users.Count
            LicensedUsers = ($Users | Where-Object { $_.isLicensed }).Count
            TotalLicenses = $Licenses.Count
            UnusedLicenses = $Licenses.available
            SecurityScore = Get-SecureScore -TenantId $Tenant.id
            ComplianceStatus = Get-ComplianceStatus -TenantId $Tenant.id
        }
    }
    catch {
        Write-Log "Error processing $($Tenant.displayName): $($_.Exception.Message)" -Level WARNING
    }
}

# Export the report
$Report | Export-Csv "reports/tenant-summary-$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
```

### Pattern 2: Compliance Dashboard

```powershell
# Get compliance data
$Standards = Get-CIPPStandards -ApiKey $ApiKey

# Calculate compliance metrics
$Metrics = @{
    TotalStandards = $Standards.Count
    Compliant = ($Standards | Where-Object { $_.Status -eq 'Compliant' }).Count
    NonCompliant = ($Standards | Where-Object { $_.Status -eq 'NonCompliant' }).Count
    InProgress = ($Standards | Where-Object { $_.Status -eq 'InProgress' }).Count
    ComplianceRate = [math]::Round((($Standards | Where-Object { $_.Status -eq 'Compliant' }).Count / $Standards.Count) * 100, 2)
}

# Generate HTML dashboard
$HTML = @"
<html>
<head><title>Compliance Dashboard</title></head>
<body>
    <h1>CIPP Compliance Dashboard</h1>
    <p>Generated: $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')</p>

    <h2>Summary</h2>
    <ul>
        <li>Total Standards: $($Metrics.TotalStandards)</li>
        <li>Compliant: $($Metrics.Compliant)</li>
        <li>Non-Compliant: $($Metrics.NonCompliant)</li>
        <li>In Progress: $($Metrics.InProgress)</li>
        <li>Compliance Rate: $($Metrics.ComplianceRate)%</li>
    </ul>

    <h2>Non-Compliant Items</h2>
    $(($Standards | Where-Object { $_.Status -eq 'NonCompliant' } | ConvertTo-Html -Fragment))
</body>
</html>
"@

$HTML | Out-File "reports/compliance-dashboard-$(Get-Date -Format 'yyyyMMdd').html"
```

### Pattern 3: License Optimization Report

```powershell
# Get all licenses across tenants
$AllLicenses = Get-AllTenantLicenses -ApiKey $ApiKey

# Analyze usage
$LicenseReport = $AllLicenses | Group-Object SKU | ForEach-Object {
    $SKU = $_.Name
    $Licenses = $_.Group

    [PSCustomObject]@{
        LicenseType = $SKU
        TotalPurchased = ($Licenses | Measure-Object Purchased -Sum).Sum
        TotalAssigned = ($Licenses | Measure-Object Assigned -Sum).Sum
        TotalAvailable = ($Licenses | Measure-Object Available -Sum).Sum
        UtilizationRate = [math]::Round((($Licenses | Measure-Object Assigned -Sum).Sum / ($Licenses | Measure-Object Purchased -Sum).Sum) * 100, 2)
        MonthlyCost = ($Licenses | Measure-Object Cost -Sum).Sum
        WastedCost = ($Licenses | Measure-Object WastedCost -Sum).Sum
    }
}

# Export and highlight wasted licenses
$LicenseReport | Sort-Object WastedCost -Descending | Export-Excel `
    -Path "reports/license-optimization-$(Get-Date -Format 'yyyyMMdd').xlsx" `
    -AutoSize `
    -TableName "LicenseUsage" `
    -ConditionalFormat @(
        @{Range = "F:F"; RuleType = "LessThan"; ConditionValue = 80; BackgroundColor = "Red"}
    )
```

## Report Output Formats

### CSV Export

```powershell
$Data | Export-Csv -Path "report.csv" -NoTypeInformation
```

### Excel Export (with formatting)

```powershell
# Requires: Install-Module ImportExcel
$Data | Export-Excel `
    -Path "report.xlsx" `
    -AutoSize `
    -TableName "Data" `
    -FreezeTopRow `
    -BoldTopRow `
    -ConditionalFormat @(
        @{Range = "D:D"; RuleType = "GreaterThan"; ConditionValue = 100; BackgroundColor = "Green"}
    )
```

### HTML Report

```powershell
$HTML = @"
<!DOCTYPE html>
<html>
<head>
    <title>Report Title</title>
    <style>
        table { border-collapse: collapse; width: 100%; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        th { background-color: #4CAF50; color: white; }
        tr:nth-child(even) { background-color: #f2f2f2; }
    </style>
</head>
<body>
    <h1>Report Title</h1>
    $($ Data | ConvertTo-Html -Fragment)
</body>
</html>
"@
$HTML | Out-File "report.html"
```

### JSON Export

```powershell
$Data | ConvertTo-Json -Depth 10 | Out-File "report.json"
```

## Email Reports

```powershell
function Send-EmailReport {
    param(
        [string]$ReportPath,
        [string[]]$Recipients,
        [string]$Subject = "CIPP Report - $(Get-Date -Format 'yyyy-MM-dd')"
    )

    $Params = @{
        To = $Recipients
        From = "cipp-reports@company.com"
        Subject = $Subject
        Body = "Please find the attached CIPP report."
        Attachments = $ReportPath
        SmtpServer = "smtp.company.com"
    }

    Send-MailMessage @Params
}
```

## Scheduling Reports

### Daily Reports

```powershell
# Task Scheduler: Run daily at 7 AM
$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument "-File C:\Scripts\Reports\Daily-Summary.ps1"

$Trigger = New-ScheduledTaskTrigger -Daily -At 7am

Register-ScheduledTask `
    -TaskName "CIPP Daily Report" `
    -Action $Action `
    -Trigger $Trigger
```

### Monthly Executive Reports

```powershell
# Task Scheduler: Run first day of month at 8 AM
$Trigger = New-ScheduledTaskTrigger `
    -Weekly `
    -DaysOfWeek Monday `
    -At 8am `
    -WeeksInterval 4
```

## Best Practices

1. **Data Collection**:
   - Cache data when possible to reduce API calls
   - Implement retry logic for API failures
   - Handle rate limiting gracefully

2. **Report Design**:
   - Include generation timestamp
   - Add summary/executive overview
   - Highlight actionable items
   - Use consistent formatting

3. **Performance**:
   - Process large datasets in chunks
   - Use parallel processing when appropriate
   - Optimize queries and filters

4. **Delivery**:
   - Schedule reports during off-hours
   - Compress large reports before emailing
   - Use secure delivery methods for sensitive data

---

**Note**: This directory is currently empty. Add your reporting scripts as you develop them.

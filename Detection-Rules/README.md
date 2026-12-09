# Splunk SPL Detection Rules

This directory contains six SPL detection query examples based on the security monitoring scenarios implemented in my Splunk SOC lab.

The detection rules cover Windows authentication failures, suspicious PowerShell execution, external NetBIOS traffic, scheduled task persistence, simulated AWS IAM privilege escalation and website brute-force activity.

Each detection focuses on identifying potentially suspicious activity using relevant security event fields, thresholds and behavioral indicators.

## Implementation Note

The original exported SPL configurations are unavailable. The queries provided in this directory are reconstructed examples based on the documented detection logic and retained project evidence. Field names and search conditions may require adjustments depending on the Splunk environment.

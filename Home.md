# Comparison of SaaS that offer synthetics checks of web-services
## Candidates:
* DataDog
* NewRelic
* Google Cloud Uptime Checks
* Azure synthetics

## Requirements:
* # of checks per month: 17760 (2 geo-locations, 5min period) x 50-100 endpoints
* support IaaC provisioning (terraform)
* calculates monitored SLI/Error Budget spent and displays as Dashboard
* allows exclude planned maintenance period from SLI/Error budget burn
* supports assertions (if GET response code is not 200 AND latency > 3500msec) for 2 consecutive checks from 2 geo-locations - consider service as DOWN, notify Incident management service(send alert of Priority 0-1-2 etc)
* sends alerts on outage detection (OpsGenie, MS Teams, PagerDuty, ServiceNow)
* send alerts on service recovery notification

Integration:
OpsGenie
SericeNow

Support checks from Regions:
EMEA
LATAM
AP
US/Canada

Special requirement:
Not hosted on Azure
Cost are predictable (e.g. billed per # of checks)


GCP Uptime checks

- Does Not support OpsGenie (there are PagerDuty,PagerDuty sync, Slack, mobile app, Web-hook



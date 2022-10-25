# Comparison of SaaS that offer synthetics checks of web-services
## Candidates:
* DataDog
* NewRelic
* Grafana Cloud
* Google Cloud Uptime Checks
* Azure synthetics

## Requirements:
* Number of checks per month: 17760 (2 geo-locations, 5min period) x 50-100 endpoints
* support IaaC provisioning (terraform)
* calculates monitored SLI/Error Budget spent and displays as Dashboard
* allows exclude planned maintenance period from SLI/Error budget burn
* supports assertions (if GET response code is not 200 AND latency > 3500msec) for 2 consecutive checks from 2 geo-locations - consider service as DOWN, notify Incident management service(send alert of Priority 0-1-2 etc)
* sends alerts on outage detection (OpsGenie, MS Teams, PagerDuty, ServiceNow)
* send alerts on service recovery notification

Integration:
* OpsGenie
* SericeNow

Support checks from Regions:
* EMEA
* LATAM
* AP
* US/Canada

Special requirement:
* Not hosted on Azure
* Costs are predictable (e.g. billed per # of checks)


### GCP Uptime checks

- Does Not support OpsGenie (there are PagerDuty,PagerDuty sync, Slack, mobile app, Web-hook
- Pricing - first 1M checks is free (roughly 112 endpoints could be checked every 5min from single locations)
Execution of Monitoring uptime checks | $0.30/1,000 executions‡ | 1 million executions per Google Cloud project
-- | -- | --
extra checks over 1M of free allotments cost $5.38 USD per 17760 checks


Execution of [Monitoring uptime checks](https://cloud.google.com/monitoring/uptime-checks/introduction)	$0.30/1,000 executions‡	1 million executions per Google Cloud project
Supported following Notification channels:

![image](https://user-images.githubusercontent.com/17558124/197755318-68b6daee-d28d-40c1-8899-88ddc0ee2d53.png)


### NewRelic
- Does Not support Time of Day scheduling to save costs
- Does Not support Maintenance windows to correct 'monitoring-based SLIs' 
- Have 1M check cap on Enterprise subscription (and it is unclear how much does it cost after 1M checks)
- Does not support OpsGenie - need manual web-hook integrations through new 'Destination' feature
- Have 10k checks cap in free subscription plan
- Assertion are complicated because SyntheticChecks and Monitors use different contexts e.g. assertion [if response code !=200 AND latency >3500ms) OR SSL expiry date <30 days) create alert and consider service is DOWN.  




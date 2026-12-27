# Comex Automation Portfolio

Automation built with n8n for Foreign Trade operations.

## FX Rate Monitor (USD/BRL)

### Problem
Checking exchange rates manually is time-consuming, and it is easy to miss thresholds that affect import costs.

### Solution
A workflow that checks the USD/BRL rate every hour on business days and sends an email when the rate crosses a defined limit.

### Tools
n8n (local), AwesomeAPI (free FX rate API) and Gmail.

### Workflow
![Workflow](screenshots/workflow.png)

1. **Schedule Trigger** runs hourly, Monday to Friday, 9:00 to 18:00 (São Paulo time).
2. **Get USD-BRL Rate** fetches the current rate.
3. **Crossed Limit?** continues only when the rate moves above R$ 5.10, avoiding repeated alerts.
4. **Send Alert** emails the current rate, daily high and low.

### How to run
1. In n8n, create a workflow and import `workflows/fx-rate-monitor.json`.
2. In **Send Alert**, connect your Gmail account and set the recipient.
3. Change `THRESHOLD` in **Crossed Limit?** if needed, then publish the workflow.

The alert memory only persists in published (scheduled) executions, not in manual tests.

### Status
This version revises the first one (hourly IF check). The alert logic was tested with sample rates; email delivery for this version has not been tested yet.

## Related project
[International Shipment Tracking](https://github.com/martinleo49/international-shipment-tracking)

---

*Built by Leonardo Nobrega — Foreign Trade MBA | International Relations*

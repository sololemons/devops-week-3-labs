# KijaniKiosk API Server - Triage Report

**Date:** 2026-03-24  
**Investigated by:** lemonsthedev  
**Server:** local linux environment (lab simulation)  
**Incident start (approximate):** 2024-01-15 03:45 (based on first WARN log entry)

---

## Summary

The system is experiencing degraded API performance caused by **high memory utilization**, **database connection failures**, and **large log files consuming disk space**.

Memory usage reached 14GB out of 15GB available RAM, and swap memory was fully utilized, significantly slowing the system. Logs indicate database connection pool exhaustion and query timeouts, which likely increased API response latency from 120ms to approximately 480ms.

---

## Process and Resource State

Memory usage check:

```bash
free -h
````

![Memory Usage](screenshots/Screenshot%20from%202026-03-24%2022-34-11.png)

Key findings:
.Total RAM: 15GB
.Used RAM: 14GB
.Available RAM: 1.1GB
.Swap usage: 4GB (100% utilized)

High swap usage indicates the system is relying on disk instead of RAM, which significantly reduces performance.

The top memory consuming processes were :

 ![rocesses](screenshots/Screenshot%20from%202026-03-24%2022-18-09.png)
  
---

## FileSystem and Disk 
```bash
du -sh /var/log/kijanikiosk/*
```

 ![Consuming Processes](screenshots/Screenshot%20from%202026-03-24%2022-18-34.png)

The large log file suggests a log rotation issue, which can increase disk I/O latency and consume storage space.

---

## Log Analysis

Log Analysis:

```bash
grep -E "ERROR|WARN" /var/log/kijanikiosk/app.log

```

 ![Processes](screenshots/Screenshot%20from%202026-03-24%2022-23-25.png)


---
## Assessment

The most likely cause of the increased latency is **resource exhaustion affecting database connectivity and overall application performance**.

The investigation revealed several contributing factors working together:

1. **High memory usage**
   - System memory usage reached approximately 14GB out of 15GB available.
   - Swap memory was fully utilized (100%), forcing the system to rely on disk instead of RAM.
   - This significantly slowed down processing and increased response times.

2. **Database connection pool saturation**
   - Logs show the connection pool reaching 85% and then 94% capacity.
   - Eventually, the pool was exhausted, causing incoming requests to be queued.
   - Queuing increased wait times and contributed directly to higher API latency.

3. **Slow database queries**
   - Multiple queries exceeded the 30-second timeout threshold.
   - Slow queries increased the time each request held a database connection, worsening pool exhaustion.

4. **Large log file impacting disk I/O**
   - The file `/var/log/kijanikiosk/access.log.1` grew to over 270MB.
   - This suggests a failure in log rotation and contributes to increased disk I/O overhead.
   - While not the primary cause, it adds additional pressure on system performance.

### Conclusion

These combined issues created a cascading failure scenario:

- High memory usage → system starts swapping  
- Swapping → slower application processing  
- Slow processing → database connections held longer  
- Connection pool exhaustion → request queuing  
- Query timeouts + DB failures → increased API latency  

This chain of events explains the observed degradation in API performance from ~120ms to ~480ms.

## Recommended Next Steps

To stabilize the system and prevent recurrence of the issue, the following actions are recommended in order of priority:

### 1. Terminate the Memory-Consuming Process
Immediately stop the unnecessary process that is consuming significant memory to restore system stability.

```bash
sudo kill 227049

```

* **Impact:** This will free up system memory and reduce reliance on swap, improving overall system responsiveness.

---

### 2. Implement Log Rotation and Clean Up Large Files
Remove the oversized log file and configure an automated policy to prevent future disk space exhaustion.

```bash
sudo rm /var/log/kijanikiosk/access.log.1
```

**Proposed Log Rotation Policy:**
Create or update the configuration file (e.g., `/etc/logrotate.d/kijanikiosk`) with the following settings:

```text
/var/log/kijanikiosk/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
}
```

* **Impact:** Ensures logs are rotated daily, compressed, and retained for only 7 days, preventing uncontrolled growth.

---

### 3. Investigate and Optimize Database Performance
Review database behavior to prevent connection bottlenecks and query latency.

* **Connection Management:** Increase connection pool size cautiously if sustained load requires it.
* **Query Optimization:** Identify and index slow queries to reduce CPU and I/O overhead.
* **Monitoring:** Implement health checks for database availability and connection exhaustion alerts.
* **Impact:** Reduces query latency and prevents connection pool exhaustion during peak traffic.
```

---
# IVT Traffic Analysis Across Apps

## Overview
This repository contains the analysis of ad traffic data across 6 mobile apps between **11–15 September 2025**.  
The goal is to understand why some apps were marked as **IVT (Invalid Traffic)** while others were not, and to identify patterns in the traffic.

## Dataset Description
The dataset includes the following columns:

Column - Description 
**Total Data Date** - Date and hour of data aggregation
**nique_idfas** - Number of unique devices seen in traffic
**unique_ips** - Number of unique IP addresses
**unique_uas** - Number of unique User-Agent strings
**total_requests** - Total ad requests sent
**requests_per_idfa** - Average requests per device
**impressions** - Number of ads actually shown
**impressions_per_idfa** - Average impressions per device
**idfa_ip_ratio** - Ratio of unique devices to IPs
**idfa_ua_ratio** - Ratio of unique devices to User-Agent strings 
**IVT** - Invalid Traffic indicator 


## Basic Insights
- **Unique Devices vs IPs:** Nearly equal → traffic seems stable for genuine users.  
- **User-Agent Diversity:** Low (17–28 types) → many devices share the same User-Agent → possible device spoofing.  
- **Requests per IDFA:** Avg ~1.04 → normal request behavior.  
- **Impressions:** Mostly zero → requests did not result in real ad delivery → potential non-human traffic.  
- **IDFA-UA Ratio:** Very high in some apps (up to 42,557) → abnormal clustering of devices → reason for IVT marking.  
- **IVT Patterns:**  
  - Non-IVT apps → stable traffic, low IDFA-UA ratio  
  - Early-IVT apps → sudden spikes in request volume & UA ratio  
  - Late-IVT apps → gradual increase in anomalies → flagged later


## Graph Insights
- Requests per IDFA: Mostly stable (~1–1.05)  
- Impressions per IDFA: Flat at 0 → indicates fake or unserved requests  
- IDFA-IP Ratio: ~1 → normal  
- IDFA-UA Ratio: Large spikes in IVT apps → clear sign of device spoofing  
- IVT Trend: Peaks correspond to high IDFA-UA ratio → correlation between traffic anomalies and IVT detection  




## Conclusion
- IVT is triggered by **abnormal traffic patterns**:  
  - Multiple devices sharing the same User-Agent  
  - Requests with zero impressions  
  - Sudden request surges  
- Apps with **stable traffic and low IDFA-UA ratios** remain non-IVT.  
- Apps with **traffic anomalies** get flagged IVT earlier or later depending on spike timing.  
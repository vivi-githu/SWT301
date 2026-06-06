# VISION AND SCOPE

## 1.3. Business Objectives

**BO-1 (Reduce Parking Search Time):**
*   **Statement:** Significantly decrease the average time employees spend searching for an available parking space during the morning rush hour (7:00–9:00 AM) to reclaim lost working hours.
*   **Scale:** Time measured in minutes from the moment a vehicle passes the entry gate until it is successfully parked in a designated slot.
*   **Meter:** System audit logs tracking the duration between the initial entrance timestamp (ALPR activation) and the slot sensor's confirmation timestamp.
*   **Past:** 12–20 minutes per vehicle on average (rising to 25–30 minutes on high congestion days).
*   **Goal:** Under 5 minutes per vehicle within 3 months following the initial release.

**BO-2 (Maximize Space Utilization Efficiency):**
*   **Statement:** Optimize the allocation of the limited 250–300 parking slots across multiple levels to handle the daily commute of 300–500 employees efficiently (Addresses RQ1, RQ2, RQ4).
*   **Scale:** Percentage ratio of effectively occupied parking slots to the total physical slot capacity of the building during peak hours.
*   **Meter:** Real-time data analysis from individual parking slot sensors compiled on the central management dashboard.
*   **Past:** Inefficient space utilization with local congestion on lower floors while higher floors remain underutilized.
*   **Goal:** Achieve a total parking space utilization efficiency of 85%–95% within 6 months following the initial release.

**BO-3 (Eliminate Entry/Exit Recording Errors):**
*   **Statement:** Replace manual security logging with automated systems to eliminate human error and secure accurate operational and financial tracking (Addresses Flow 1, 2, and 6).
*   **Scale:** Percentage rate of human errors, mismatched vehicle records, or discrepancies in vehicle entry/exit logs.
*   **Meter:** Discrepancy audits comparing physical security spot-checks against automated database transaction records.
*   **Past:** 5%–10% error rate due to reliance on basic ticketing and manual paper logs.
*   **Goal:** Near 0% error rate immediately upon system deployment.

**BO-4 (Reclaim Productive Employee-Hours):**
*   **Statement:** Directly translate reduced parking delays into a measurable increase in effective corporate work time.
*   **Scale:** Cumulative employee-hours saved per week from parking-related delays and external walking overhead.
*   **Meter:** Monthly HR productivity estimations derived from the system’s average gate-to-slot duration reductions.
*   **Goal:** Save approximately 300–600 total employee-hours per week within 6 months following the initial release.

---

## 1.4. Success Metrics

| ID | Success Metric | Target KPI | Data Collection Method | Ref. Objective |
| :--- | :--- | :--- | :--- | :--- |
| **SM-1** | System Gate Throughput | ≥ 95% of all daily commuting vehicles (cars and motorbikes) are checked in/out automatically without manual staff log entry. | Automated counter of manual overrides/staff key-ins vs. total ALPR system transactions. | **BO-1, BO-3** |
| **SM-2** | Target Search Time Achievement | Average search time during the 7:00–9:00 AM rush hour is strictly maintained between 3–5 minutes. | Automated tracking of specific parking session durations (Gate-in to Slot-occupied). | **BO-1, BO-4** |
| **SM-3** | Peak Utilization Threshold | The building maintains a stable occupancy rate of 85%–95% on heavy commuting days without creating internal gridlock. | Continuous real-time data streaming from geomagnetic/ultrasonic slot sensors. | **BO-2** |
| **SM-4** | User Satisfaction Growth | ≥ 80% of commuting employees rate the system "Satisfactory" or higher regarding ease of finding spaces on the quarterly feedback survey. | Analysis of employee responses submitted through the mobile app's built-in feedback feature. | **BO-4** |

---

## 1.6. Business Risks

| Risk ID | Risk Description | Probability (P) | Impact (I) | Risk Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **BR-1** | **Driver Anarchy / Signage Disregard:** Drivers ignore the AI-allocated slot directions (e.g., trying to park on Floor 1 when directed to Floor 3), causing data desynchronization and local congestion (Addresses RQ1, RQ3). | 0.6 | 8 | 1. Implement highly visible dynamic LED digital displays at the entrance of each floor.<br>2. Program the mobile app to send real-time sound/vibration alerts if a user misparks.<br>3. Enable security staff to temporarily suspend pre-booking privileges for repeat offenders. |
| **BR-2** | **Peak-Hour Hardware Failures:** ALPR cameras fail to read plates due to bad weather or dirty plates, or a physical barrier gate malfunctions during the critical 7:00–9:00 AM rush hour, causing an instant backup onto public streets. | 0.3 | 9 | 1. Equip gate staff with handheld mobile POS devices to instantly scan temporary QR codes or manually type plates.<br>2. Establish a hardware "Manual Overwrite Mode" allowing gates to remain physically locked open if absolute system failure occurs. |
| **BR-3** | **Pre-Booking Speculation / Slot Hoarding:** Employees reserve slots via the online system but fail to show up, leaving the limited 250–300 capacity artificiality locked and forcing others to park externally (Addresses Flow 5). | 0.5 | 7 | 1. Implement a strict "Auto-Cancellation Policy" where a reservation is voided if the vehicle does not check in within 15 minutes of the reserved time.<br>2. Limit maximum advance booking windows to a rolling 24-hour basis. |

---

## 1.7. Business Assumptions and Dependencies

### Business Assumptions:
*   **AS-1 (Structural Alignment):** It is assumed that the physical zoning layout of the parking building (e.g., clear separation of car and motorbike lanes/floors) is physically compatible with the AI algorithm's mathematical allocation rules (Addresses RQ1).
*   **AS-2 (Smart Device Ownership):** It is assumed that at least 95% of commuting employees own a compatible smartphone (iOS/Android) and are willing to use it for real-time slot tracking, notifications, and gate verification.
*   **AS-3 (Sufficient External Fallback):** It is assumed that existing external parking areas will remain accessible during the initial rollout phase to accommodate any excess vehicles when the 250–300 building slot limit is completely saturated.

### Business Dependencies:
*   **DE-1 (End-to-End Hardware Interoperability):** The software system is completely dependent on the precision, data-refresh rate, and mechanical reliability of third-party hardware components: ALPR camera nodes, smart loop sensors, physical barrier motors, and individual slot sensors.
*   **DE-2 (Intra-Building Network Resilience):** The system relies on continuous, high-speed, low-latency (≤ 100ms) local Wi-Fi mesh or LAN network connectivity across all floors (including deep structural blind spots) to synchronize real-time slot tracking and prevent gate lags.
*   **DE-3 (Corporate HR Database Integration):** The authentication, validation of employee vehicle profiles, and access rights depend on seamless, secure API connectivity with Process Impact's existing corporate HR and employee active directory database.

# VISION AND SCOPE DOCUMENT

## PROJECT: PARKING BUILDING MANAGEMENT SYSTEM (PBMS)

---

## 1. Business Requirements

### 1.3. Business Objectives

**BO-1 (Maximize Gate Clearance Throughput):**
*   **Statement:** Reduce the average processing time at each checkpoint (Check-in/Check-out) to completely eliminate vehicle congestion at the building's entrances and exits during peak hours (7:30 - 8:30 AM and 5:30 - 6:30 PM).
*   **Scale:** Time measured in seconds from the moment a vehicle stops in front of the barrier until the barrier is fully opened.
*   **Meter:** Examination of System Logs comparing the timestamp of the Automatic License Plate Recognition (ALPR) camera activation against the timestamp of the barrier open command execution.
*   **Past:** 15 - 20 seconds per vehicle (due to manual license plate entry or manual RFID card tapping by staff).
*   **Goal:** Less than or equal to 3 seconds for Check-in and less than or equal to 5 seconds for Check-out (including cashless payment processing).

**BO-2 (Optimize Parking Space Occupancy via AI):**
*   **Statement:** Increase the Occupancy Rate in remote or higher parking levels (which drivers traditionally avoid) through an automated AI slot allocation algorithm (Addresses RQ2, RQ4).
*   **Scale:** Percentage ratio of occupied slots to the total available slots on each floor.
*   **Meter:** Real-time data aggregation from parking slot sensors and the management dashboard reports.
*   **Past:** Occupancy rates on higher levels (e.g., Floors 4 and 5) remain below 45%, while lower levels are constantly overloaded.
*   **Goal:** Achieve an evenly distributed occupancy rate of 80% - 85% across all levels during peak hours.

**BO-3 (Eliminate Revenue Leakage):**
*   **Statement:** Completely eliminate financial discrepancies and cash fraud resulting from manual calculations during exceptional business scenarios, such as lost tickets, mismatched license plates, or overstayed parking sessions (Addresses Flow 6).
*   **Scale:** Discrepancy rate between the actual collected revenue and the system-calculated fee based on the configured tariff policies (Addresses Flow 4).
*   **Meter:** End-of-day automated reconciliation between integrated payment gateways (E-wallets/VietQR) and the central system database.
*   **Goal:** 0% financial discrepancy rate.

---

### 1.4. Success Metrics

| ID | Success Metric | Target KPI | Data Collection Method | Project Objective |
| :--- | :--- | :--- | :--- | :--- |
| **SM-1** | Automated Processing Rate | Greater than or equal to 90% of all vehicle check-ins and check-outs are handled autonomously by the system without any manual intervention from Parking Staff. | System log audit counting the number of manual overrides or manual plate typing sessions against total sessions. | **BO-1** |
| **SM-2** | Average Parking Search Time | Reduced from an average of 7 minutes to under 3 minutes per vehicle to locate and park in an assigned slot (Addresses RQ2). | Sampling of video surveillance timestamps from gate entry to vehicle engine shut-off at the slot. | **BO-2** |
| **SM-3** | Exception Handling Duration | Manual processing time for exceptional scenarios (lost tickets, mismatched vehicle data) shall not exceed 3 minutes per case. | System audit logs tracking time elapsed from the moment staff flags an "Exception" until the session terminates. | **BO-3** |
| **SM-4** | Pre-booking Feature Adoption Rate | At least 25% of transient drivers utilize the mobile app's pre-booking feature (Optional Flow 5) before arriving. | Monthly aggregation of successfully fulfilled booking orders on the system database. | **BO-2** |

---

### 1.6. Business Risks

| Risk ID | Risk Description | Probability (P) | Impact (I) | Risk Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **BR-1** | **Driver Non-compliance with AI Allocation:** Drivers ignore the slot assigned by the AI algorithm and park in unauthorized zones or lower floors (Addresses RQ1, RQ3). | 0.6 | 7 | 1. Implement automatic card/account blocking via slot sensors if a vehicle misparks.<br>2. Install dynamic LED lights at each slot (flashing Red if occupied by an unassigned vehicle).<br>3. Introduce penalty fees within the pricing configuration rules (Flow 4). |
| **BR-2** | **Hardware/Environmental Edge Cases at Gates:** Poor lighting, heavy rain, or dirty license plates cause ALPR camera failures, leading to gridlock at the gates. | 0.4 | 8 | 1. Equip Parking Staff with handheld mobile POS devices for rapid QR scanning or manual plate entry during emergencies.<br>2. Design a "Fallback Gate Mode" to instantly switch to traditional paper/RFID ticket dispensing if the AI network drops. |
| **BR-3** | **Algorithmic Multi-Criteria Conflict During Peak Hours:** The AI algorithm suffers computation lag or loops indefinitely when trying to balance too many criteria (distance, floor, vehicle type, occupancy) under high traffic pressure (Addresses RQ3, RQ4). | 0.3 | 6 | 1. Implement a dynamic threshold mechanism: During peak hours, the system automatically shifts to an "Emergency Clearance Mode" (assigning any nearest available slot) rather than seeking absolute optimal placement. |

---

### 1.7. Business Assumptions and Dependencies

#### Business Assumptions:
*   **AS-1 (Physical Infrastructure Capacity):** It is assumed that the physical layout of the parking building (number of levels, ramp width, entrance/exit lanes) structurally supports the zoning of vehicles by type without causing internal traffic conflicts (Addresses RQ1).
*   **AS-2 (User Technical Literacy):** It is assumed that the majority of Drivers entering the facility possess smartphones with mobile internet (4G/5G) and can easily interpret digital LED signage and app-based directions.
*   **AS-3 (Legal and Data Privacy Compliance):** It is assumed that capturing vehicle images, driver faces, and plate numbers for building security and automation is legally permitted and fully compliant with local data privacy regulations.

#### Business Dependencies:
*   **DE-1 (Third-Party Hardware Reliability):** The software management system depends entirely on the accuracy and latency response of hardware provided by external vendors, including: ultrasonic/geomagnetic slot sensors, specialized ALPR cameras, and automatic barrier controllers.
*   **DE-2 (Building Network Infrastructure):** Because the system requires real-time data transmission for images and slot updates, it depends on a high-bandwidth, low-latency (less than or equal to 100ms) local LAN/Wi-Fi mesh network, especially in deep basements or high floors prone to signal dead zones.
*   **DE-3 (External Payment Gateway Availability):** The check-out and automated exit flow (Flow 2) depends on the uptime and API response times of third-party payment gateways (VietQR, banking APIs, E-wallets). Any service outage on the bank's side will directly cause immediate gate congestion.

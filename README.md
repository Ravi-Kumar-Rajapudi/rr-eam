# RR Enterprise Asset Management (RR-EAM)

**RR Enterprise Asset Management (RR-EAM)** is a lightweight, responsive, browser-based asset lifecycle and maintenance management application created by **Ravi Kumar Rajapudi**. Designed for manufacturing plants, electric utilities, data centers, and field service teams, RR-EAM centralizes physical asset tracking, preventive maintenance scheduling, and operational reporting into a zero-dependency web interface.

---

## Features

- **Executive Operations Dashboard:** Real-time KPI cards displaying total fleet valuation, operational readiness, active vs. completed work orders, and critical maintenance alerts.
- **Centralized Asset Registry:** Track industrial robotics, high-voltage grid substations, and enterprise servers with serial numbers, site assignments, condition ratings, and lifecycle statuses.
- **Work Order Lifecycle Management:** Create, prioritize, assign, and close corrective and preventive maintenance tickets with technician tracking and resolution notes.
- **One-Click CSV Exports:** Export asset registries and maintenance logs to CSV for offline auditing, compliance reviews, and executive reporting.
- **Integrated User Guide & Creator Profile:** Built-in interactive documentation and creator overview accessible directly from the navigation bar.

---

**Author & Contact**
Creator: Ravi Kumar Rajapudi
Email: rajapudiravi@gmail.com

**License**
This project is open for evaluation, internal demonstration, and educational use. Contact the author for commercial licensing or customization inquiries.

<div align="center">
  <img src="Designer.png" alt="RR Enterprise Asset Management Logo" width="220" />
  <h1>RR Enterprise Asset Management (RR-EAM)</h1>
  <p><strong>Comprehensive End-User Manual, Functional Walkthrough &amp; Administration Guide</strong></p>
  <p>
    <em>Architected &amp; Created by <strong>Ravi Kumar Rajapudi</strong></em> &bull;
    <a href="mailto:rajapudiravi@gmail.com">rajapudiravi@gmail.com</a> &bull;
    <a href="RR_Enterprise_Asset_Management_User_Guide.docx">Download Full Word User Guide (.docx)</a>
  </p>
</div>

---

## Table of Contents

- [Document Control & Version History](#document-control--version-history)
- [1. Executive Overview & System Architecture](#1-executive-overview--system-architecture)
- [2. Getting Started, Deployment & Workspace Layout](#2-getting-started-deployment--workspace-layout)
- [3. Executive Operations Dashboard](#3-executive-operations-dashboard)
- [4. Centralized Asset Registry Management](#4-centralized-asset-registry-management)
- [5. Work Order Lifecycle Management](#5-work-order-lifecycle-management)
- [6. Analytics, Reporting & CSV Data Exports](#6-analytics-reporting--csv-data-exports)
- [7. Industry Use Cases & Operational Workflows](#7-industry-use-cases--operational-workflows)
- [8. Troubleshooting, Best Practices & Author Support](#8-troubleshooting-best-practices--author-support)

---

## Document Control & Version History

| Version | Effective Date | Author | Summary of Enhancements |
| :--- | :--- | :--- | :--- |
| **v1.0** | October 2026 | Ravi Kumar Rajapudi | Initial release of RR-EAM core dashboard, asset registry, and work order tracker. |
| **v2.0** | November 2026 | Ravi Kumar Rajapudi | Added one-click CSV data export engine, multi-site filtering, and interactive user guide modal. |
| **v2.4** | December 2026 | Ravi Kumar Rajapudi | Integrated official RR Enterprise Asset Management branding, creator profile, and support channel (`rajapudiravi@gmail.com`). |

---

## 1. Executive Overview & System Architecture

**RR Enterprise Asset Management (RR-EAM)** is a streamlined, browser-based Enterprise Asset Management and Computerized Maintenance Management System (CMMS) architected by **Ravi Kumar Rajapudi**. Purpose-built to eliminate the complexity and licensing overhead of legacy monolithic EAM suites, RR-EAM delivers immediate visibility into physical asset health, capital valuation, preventive maintenance compliance, and corrective work order execution.

<p align="center">
  <img src="EAM.jpg" alt="RR Enterprise Asset Management Ecosystem" width="750" />
</p>

### 1.1 Core Functional Pillars

- **Unified Asset Lifecycle Governance:** Maintain an authoritative registry of mission-critical equipment—from high-voltage grid substations and automated robotic assembly cells to enterprise server racks—complete with serial numbers, acquisition costs, site locations, and real-time operational statuses.
- **Closed-Loop Work Order Execution:** Standardize how maintenance teams log, prioritize, assign, and resolve preventive (PM) and corrective (CM) maintenance tickets with full technician accountability and audit notes.
- **Executive KPI & Fleet Health Telemetry:** Monitor total fleet valuation, operational readiness percentages, open maintenance backlogs, and high-priority critical alerts from a single executive command center.
- **Zero-Dependency Portability & Instant Deployment:** Engineered in clean HTML5, CSS3, and Vanilla JavaScript, RR-EAM runs natively in any modern web browser without external servers, database installations, or runtime dependencies.
- **Audit-Ready CSV Reporting:** Export filtered or complete asset registries and maintenance work order histories in standardized CSV format for compliance reviews, ERP reconciliation, and executive presentations.

### 1.2 Supported Industrial Domains

| Industry Vertical | Representative Managed Assets | Primary Operational Benefit |
| :--- | :--- | :--- |
| **EV & Discrete Manufacturing** | Robotic welding arms, CNC machining centers, automated guided vehicles (AGVs), paint-shop curing ovens. | Minimizes unplanned line stoppages through condition-based monitoring and rapid corrective dispatch. |
| **Electric Utilities & Power Grid** | High-voltage transmission towers, step-down transformers, switchgear banks, smart substation relays. | Supports mobile field inspections, safety compliance tracking, and outage prevention. |
| **Data Centers & Cloud Infrastructure** | Enterprise compute racks, UPS battery arrays, CRAC precision cooling units, backup diesel generators. | Protects uptime SLAs by enforcing strict preventive maintenance schedules on critical power/cooling nodes. |
| **Field Service & Fleet Operations** | Mobile diagnostic units, utility service trucks, portable telemetry analyzers, remote pumping stations. | Enables field engineers to log real-time asset condition updates and close work orders on-site. |

---

## 2. Getting Started, Deployment & Workspace Layout

### 2.1 System Requirements

- **Supported Web Browsers:** Google Chrome (v110+), Microsoft Edge (v110+), Mozilla Firefox (v110+), or Apple Safari (v16+).
- **Display Resolution:** Responsive layout supports desktop monitors (1920x1080 and 4K), laptops (1366x768+), and field tablets (iPadOS / Android tablets in landscape or portrait orientation).
- **Network Connectivity:** Works offline when opened locally from disk, or online when hosted via GitHub Pages or an internal corporate web server.

### 2.2 Launching RR-EAM Locally or via GitHub Pages

1. **Obtain the Application Package:** Ensure `index.html`, the official logo file (`Designer.png`), creator portrait (`Ravi_99.jpg`), and all supporting visual assets are stored together in the same root directory.
2. **Local Execution:** Double-click `index.html` (or right-click and select **Open With > Chrome/Edge**) to launch the RR-EAM workspace immediately in your browser.
3. **Cloud Hosting via GitHub Pages:** Upload all root files to a public GitHub repository, navigate to **Settings > Pages**, set **Source** to `Deploy from a branch` (`main` / `root`), and access the live web URL at `https://<username>.github.io/<repository-name>/`.

> **Data Persistence Notice (Browser LocalStorage):** RR-EAM automatically persists newly added assets, updated equipment statuses, and created/closed work orders inside your browser's `LocalStorage` engine. Always use the **CSV Export** feature before clearing browser cache or switching workstations to preserve a portable backup.

### 2.3 Top Navigation Bar & Workspace Architecture

| UI Control / Element | Location | Functional Behavior |
| :--- | :--- | :--- |
| **RR Brand Emblem (`Designer.png`)** | Top-Left | Displays the official RR Enterprise Asset Management logo; clicking returns the user to the Executive Dashboard. |
| **Dashboard Tab** | Primary Nav | Opens the Executive Operations Dashboard with live KPI summary cards, asset health distribution, and recent alerts. |
| **Assets Registry Tab** | Primary Nav | Displays the searchable, filterable master inventory table along with the `+ Register New Asset` action button. |
| **Work Orders Tab** | Primary Nav | Opens the maintenance execution board for creating, filtering, prioritizing, and completing maintenance tickets. |
| **User Guide Button** | Utility Nav | Launches the built-in quick-reference documentation overlay directly inside the web application. |
| **Creator Profile Badge** | Top-Right | Displays creator attribution for Ravi Kumar Rajapudi (`Ravi_99.jpg`) and opens the contact & architecture modal (`rajapudiravi@gmail.com`). |

---

## 3. Executive Operations Dashboard

Upon launching RR-EAM, users land on the **Executive Operations Dashboard**, aggregating real-time metrics from both the Asset Registry and the Work Order module.

<p align="center">
  <img src="Dashboard-Image.jpg" alt="Executive Operations Dashboard" width="750" />
</p>

### 3.1 Key Performance Indicator (KPI) Cards

| KPI Metric Card | Calculation & Data Source | Operational Decision Use |
| :--- | :--- | :--- |
| **Total Managed Assets** | Count of all physical assets currently registered across all enterprise sites. | Verify fleet expansion and ensure 100% asset onboarding coverage. |
| **Total Fleet Valuation ($)** | Sum of acquisition/replacement values across all active and standby assets. | Supports capital expenditure (CapEx) reporting and insurance auditing. |
| **Operational Availability (%)** | Percentage of assets currently in `Operational` status versus total fleet count. | Target benchmark is `>= 95.0%` for continuous manufacturing and utility grids. |
| **Open Work Orders** | Count of active maintenance tickets in `Open` or `In Progress` state. | Tracks immediate maintenance backlog requiring technician dispatch. |
| **Critical Priority Alerts** | Count of high-severity work orders or assets flagged in `Critical / Down` condition. | Requires immediate escalation to site reliability engineering (SRE) leads. |

### 3.2 Fleet Health & Maintenance Backlog Summaries

- **Asset Status Breakdown:** Visual progress bars categorize the entire fleet into **Operational (Healthy)**, **Under Maintenance (Scheduled PM/CM)**, and **Critical / Offline (Unplanned Outage)**, updating dynamically whenever an asset record is modified.
- **Recent Critical Work Orders Feed:** Highlights the most urgent open maintenance tickets directly on the dashboard for rapid dispatch.

---

## 4. Centralized Asset Registry Management

### 4.1 Asset Data Schema & Field Definitions

| Field Name | Description & Formatting Example | Required |
| :--- | :--- | :--- |
| **Asset ID** | Auto-generated or user-defined unique identifier (e.g., `AST-1001`). | Yes (Unique) |
| **Asset Name** | Descriptive equipment title (e.g., `FANUC R-2000iC Welding Robot #4`). | Yes |
| **Category** | Classification: `Manufacturing Robotics`, `Power Grid`, `Data Center IT`, `HVAC & Facilities`, `Fleet`. | Yes |
| **Site / Location** | Physical plant, substation, or server hall (e.g., `Dearborn EV Plant - Bay 4`). | Yes |
| **Serial / Model Number** | OEM serial code for warranty claims and spare parts procurement. | Recommended |
| **Operational Status** | Lifecycle state: `Operational`, `Maintenance`, `Warning`, or `Offline`. | Yes |
| **Health Score (%)** | Numeric condition index from `0%` to `100%` based on latest inspection. | Yes |
| **Asset Value ($)** | Capital acquisition or replacement cost in USD. | Yes |
| **Last Inspection Date** | ISO date (`YYYY-MM-DD`) of the most recent preventive check. | Auto / Manual |

### 4.2 Registering a New Enterprise Asset

1. **Navigate to Assets:** Click the **Assets** tab in the top navigation bar to open the master asset inventory table.
2. **Open Registration Form:** Click the **+ Add New Asset** button located at the upper-right corner of the Asset Registry panel.
3. **Populate Equipment Metadata:** Enter the Asset Name, select the appropriate Category, specify the Site/Location, and input the OEM Serial Number and Capital Value ($).
4. **Set Initial Status & Health:** Select the initial Operational Status (typically `Operational`) and assign an initial Health Score (e.g., `98%`).
5. **Commit Record:** Click **Save Asset**. The new equipment immediately appears in the registry table and increments the Executive Dashboard KPI totals.

### 4.3 Searching, Filtering & Updating Asset Records

- **Instant Keyword Search:** Type any partial Asset ID, equipment name, serial number, or facility name into the search bar to filter matching rows in real time.
- **Category & Status Filters:** Use the dropdown selectors above the table to isolate specific asset classes or filter strictly for assets in `Maintenance` or `Offline` states.
- **Inline Status Updates & Deletion:** Click the **Edit** action icon on any asset row to update its health score after an inspection, change its operational status, or click **Delete** to decommission retired equipment.

---

## 5. Work Order Lifecycle Management

### 5.1 Work Order Types & Priority Matrix

| Priority Level | Target SLA Response | Triggering Operational Condition | System Handling |
| :--- | :--- | :--- | :--- |
| **Critical (P1)** | Immediate (`< 2 Hours`) | Safety hazard, total production line stoppage, or primary grid transformer trip. | Asset status automatically flags for urgent supervisor review. |
| **High (P2)** | Same Shift (`< 8 Hours`) | Degraded asset performance, redundant node failure, or abnormal thermal reading. | Prioritized at the top of the active technician dispatch queue. |
| **Medium (P3)** | Within 48 Hours | Routine corrective repair where backup capacity is available. | Scheduled into standard daily maintenance windows. |
| **Low / Preventive (P4)** | Scheduled Cycle | Planned Preventive Maintenance (PM), lubrication, calibration, or firmware patching. | Executed during planned downtime to extend asset lifespan. |

### 5.2 Creating and Assigning a Maintenance Work Order

1. **Open Work Orders View:** Click the **Work Orders** tab in the main navigation menu.
2. **Initiate Ticket:** Click **+ Create Work Order** to launch the maintenance dispatch modal.
3. **Link Target Asset:** Select the affected equipment from the dropdown list of registered assets (automatically links Asset ID and Site Location).
4. **Define Scope & Priority:** Choose Maintenance Type (`Preventive`, `Corrective`, `Inspection`, or `Emergency`), assign Priority (`Critical`, `High`, `Medium`, `Low`), and enter detailed diagnostic instructions.
5. **Assign Field Technician:** Enter the assigned engineer or technician name and target due date, then click **Submit Work Order**.

### 5.3 Advancing Status & Closing Completed Work Orders

1. **Open (Pending Dispatch):** Newly logged maintenance request awaiting technician mobilization.
2. **In Progress (Active Execution):** Technician is actively diagnosing or repairing the asset on-site. Click **Start Work** to transition an Open ticket to In Progress.
3. **Completed (Verified Closure):** Once repairs or preventive checks are finished, click **Complete** to mark the ticket resolved. Closing a work order automatically updates dashboard completion metrics and restores fleet readiness indicators.

> **Best Practice:** When closing a Critical or Corrective work order for an asset previously marked `Offline` or `Maintenance`, verify in the **Assets** tab that the equipment's status is restored to `Operational` and its Health Score is updated.

---

## 6. Analytics, Reporting & CSV Data Exports

### 6.1 Exporting Asset Registry Data

1. **Apply Desired Filters:** In the **Assets** view, optionally filter by Category or Status (or leave filters on `All` for a complete enterprise inventory export).
2. **Trigger CSV Download:** Click the **Export Assets CSV** button in the toolbar.
3. **Inspect Generated File:** Your browser immediately downloads a timestamped CSV file (`RR_EAM_Assets_Export.csv`) containing all asset attributes.

### 6.2 Exporting Maintenance Work Order Logs

1. **Open Work Orders Toolbar:** Navigate to the **Work Orders** tab and filter by status (`Open`, `In Progress`, `Completed`) if desired.
2. **Download Maintenance Ledger:** Click **Export Work Orders CSV** to generate a structured maintenance audit file containing Work Order ID, Linked Asset, Maintenance Type, Priority, Assigned Technician, Due Date, and Resolution Status.

---

## 7. Industry Use Cases & Operational Workflows

### 7.1 Automotive & EV Manufacturing Plant Operations
Reliability engineers register each articulated welding and battery-handling robot in RR-EAM with its bay location and replacement value. When cycle-time telemetry indicates servo motor wear, an engineer logs a High-priority Preventive Work Order for the weekend maintenance window—preventing costly mid-shift line stoppages.

<p align="center">
  <img src="Ford-Rouge-Electric-Vehicle-Center.jpg" alt="EV Manufacturing Robotic Assembly" width="700" />
</p>

### 7.2 High-Voltage Electric Power Transmission & Substation Management
Electric utility field crews inspect overhead transmission towers, insulators, and substation transformers across wide geographic corridors. Using RR-EAM on field tablets, linemen and substation engineers verify asset serial records, record thermal inspection results, and dispatch immediate corrective tickets.

<p align="center">
  <img src="ult-solution-mobile-banner.jpeg" alt="High-Voltage Power Grid Inspection" width="700" />
</p>

### 7.3 Enterprise Data Center & Critical IT Infrastructure
Data center operations teams manage high-density server racks, uninterruptible power supplies (UPS), and precision cooling units—tracking hardware lifecycle health, scheduling quarterly battery bank load tests, and exporting compliance reports for uptime certifications.

<p align="center">
  <img src="MAS_9_2_2.jpg" alt="Enterprise Data Center Infrastructure Operations" width="700" />
</p>

---

## 8. Troubleshooting, Best Practices & Author Support

### 8.1 Common Troubleshooting Scenarios

| Symptom / Issue | Probable Root Cause | Recommended Resolution |
| :--- | :--- | :--- |
| **Logo or photos do not render when opening `index.html`** | Image files were moved into a subfolder or renamed. | Ensure `Designer.png`, `Ravi_99.jpg`, and all visual assets remain in the exact same root folder as `index.html`. |
| **Newly added assets disappear after switching browsers** | Browser `LocalStorage` is isolated per browser vendor and device. | Export your data via **Export Assets CSV** before switching browsers or clearing site data. |
| **GitHub Pages displays a 404 Not Found error** | Main HTML file is not named `index.html` or Pages branch is misconfigured. | Verify `index.html` is at the repository root and **Settings > Pages** points to the `main` branch (`/ root`). |
| **CSV export file does not download automatically** | Browser pop-up or download blocker is active. | Allow file downloads for the site in your browser's address-bar permissions menu. |

### 8.2 Operational Governance Best Practices

- **Standardize Asset Naming Conventions:** Adopt a consistent taxonomy such as `[SITE]-[SYSTEM]-[UNIT#]` (e.g., `ATL-SUB01-XFMR02`) so search and CSV sorting remain clean as your registry scales.
- **Perform Weekly CSV Snapshots:** Download both the Asset Registry CSV and Work Orders CSV every Friday to maintain an immutable historical archive.
- **Conduct Monthly Health Score Audits:** Review all assets scoring below `80%` on the Executive Dashboard and convert recurring corrective repairs into scheduled preventive maintenance cycles.

---

## About the Creator & Technical Support

<table>
  <tr>
    <td width="160" align="center">
      <img src="Ravi_99.jpg" alt="Ravi Kumar Rajapudi" width="130" />
    </td>
    <td>
      <h3>Ravi Kumar Rajapudi</h3>
      <p><strong>Creator &amp; Principal Architect — RR Enterprise Asset Management (RR-EAM)</strong></p>
      <p>For technical support, feature enhancement requests, enterprise customization inquiries, or deployment assistance with the RR-EAM platform, please reach out directly:</p>
      <p><strong>Email Support:</strong> <a href="mailto:rajapudiravi@gmail.com">rajapudiravi@gmail.com</a></p>
    </td>
  </tr>
</table>

# Barangay Dinurobo Management System (BIMS) — UI Prototype

A web-based user interface (UI) prototype demonstrating how residents and barangay officials interact with the **Barangay Dinurobo Management System**. Built as an interactive frontend prototype with simulated workflows and fictional sample data.



## Student Information
Orbillo, Vince Elliot C. /
Romero, Jhon Francis L. /
Miranda, Pauline Marie S /
Aspe, Ashley Mae M. /
Maranan, Airam Genieve A. /





## How to Open and Run the Prototype

No backend server, database, or package installation is required. All styles and icons load via CDN in a single self-contained HTML file (`index.html`).

### Option 1: Open Directly in Any Web Browser
1. Clone or download this repository to your computer.
2. Locate `index.html` in the root folder.
3. Double-click `index.html` (or right-click → **Open with** → Google Chrome / Microsoft Edge / Firefox).

### Option 2: Run Using Visual Studio Code (Live Server)
1. Open the repository folder in **Visual Studio Code**.
2. Install the **Live Server** extension (if not already installed).
3. Right-click `index.html` and select **Open with Live Server** to launch it locally in your browser.

---

## Walkthrough of the Main End-to-End User Flow

1. **Submit a Document Request (Resident Portal):**
   * On the **Resident Portal**, navigate to **Request Document** (`FR-02`).
   * Select a certificate type (e.g., *Barangay Clearance*), review or adjust the pre-filled fictional resident details, and click **Submit Request**.
   * A confirmation slip with a unique reference number (e.g., `BRGY-2026-0842`) is generated (`FR-04`).
2. **Track Initial Request Status (Resident Portal):**
   * Click **Track Request Status** (`FR-03`) to view the newly submitted request at Stage 1 (*Submitted*) on the 4-stage progress tracker.
3. **Process & Approve Request (Staff / Admin Portal):**
   * Click **Staff / Admin Portal** in the top navigation bar and open **Document Requests** (`FR-07`).
   * Locate the pending request, click **Process / Update**, change the status to **Ready for Pickup**, and save.
4. **Verify Updated Outcome (Resident Portal):**
   * Switch back to the **Resident Portal** → **Track Request Status** (`FR-03`) to verify that the status bar and badge have updated live to **Ready for Pickup**.

---

## Functional Requirements Checklist

| Req. ID | Proposed Functional Requirement | Corresponding Screen / Section in Prototype |
| :--- | :--- | :--- |
| **FR-01** | **Resident Portal Dashboard & Quick Services** | **Resident Portal → Home / Overview** (Hero banner, quick-action service cards, recent request summary) |
| **FR-02** | **Online Document / Certificate Request Form** | **Resident Portal → Request Document** (Interactive certificate selector, pre-filled fictional applicant form, purpose & fee summary) |
| **FR-03** | **Real-Time Document Request Status Tracker** | **Resident Portal → Track Request Status** (Searchable reference lookup and 4-stage visual progress stepper) |
| **FR-04** | **Digital Confirmation Slip & Reference Generation** | **Resident Portal → Request Document → Submission Confirmation Modal** (Generated reference code, timestamp, and pickup instructions) |
| **FR-05** | **Barangay Announcements, Events & Hotlines** | **Resident Portal → Announcements & Hotlines** (Community advisories, event cards, and Barangay Dinurobo emergency contact directory) |
| **FR-06** | **Staff / Admin Operations Dashboard** | **Staff / Admin Portal → Dashboard Overview** (KPI summary cards for pending clearances, registered residents, active blotters, and recent activity) |
| **FR-07** | **Document Request Verification & Approval Queue** | **Staff / Admin Portal → Document Requests** (Filterable request table with **Process / Update** modal to approve, reject, or mark requests *Ready for Pickup*) |
| **FR-08** | **Registry of Barangay Inhabitants (RBI) Profiling** | **Staff / Admin Portal → Resident Registry (RBI)** (Searchable resident table, household details, and **Add / View Resident** profile modal) |
| **FR-09** | **Blotter & Incident Report Logging** | **Staff / Admin Portal → Blotter & Incidents** (Incident log table with case status badges and **Log New Blotter** dialog) |

# Barangay Dinurobo Management System (BIMS) — UI Prototype

A web-based user interface (UI) prototype demonstrating how residents and barangay officials interact with the **Barangay Dinurobo Management System** (District IV, Quezon City). Built as an interactive frontend prototype with simulated workflows and 100% fictional sample data.

## Student Information

* Orbillo, Vince Elliot C.
* Romero, Jhon Francis L.
* Miranda, Pauline Marie S.
* Aspe, Ashley Mae M.
* Maranan, Airam Genieve A.

---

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
* On the **Resident Portal**, navigate to **Request Document** (`FR-02`) from the left sidebar or click **+ Request Barangay Document** on the **Resident Home** dashboard (`FR-01`).


* **Step 1:** Choose a certificate type (e.g., *Barangay Clearance*, *Certificate of Indigency*, *Certificate of Residency*, or *Barangay Business Clearance*) to view its fee, estimated processing time, and requirements, then click **Continue to Application Form →**.


* **Step 2 & 3:** Complete the **Applicant Details** and submit to generate a **Confirmation & Slip** with a unique reference number (e.g., `BRGY-2026-0848`).




2. **Track Initial Request Status (Resident Portal):**
* Click **Track My Requests** (`FR-03`) in the sidebar to search by reference number or view the newly submitted request at Stage 1 (*Submitted*) on the 4-stage progress tracker (*Submitted* → *Under Verification* → *Ready for Pickup* → *Released*).




3. **Process & Approve Request (Staff / Admin Portal):**
* Click **Staff / Admin Portal** in the top navigation bar and open **Document Requests** (`FR-07`).


* Locate the pending request (e.g., *Juan M. Dela Cruz*), click **Process / Update**, update the status to **Ready for Pickup** (with staff remarks), and save.




4. **Verify Updated Outcome (Resident Portal):**
* Switch back to the **Resident Portal** → **Track My Requests** (`FR-03`) to verify that the status badge, 4-stage tracker, and staff remarks have updated live to **Ready for Pickup**.




5. **File & Manage a Blotter / Community Concern (End-to-End):**
* On the **Resident Portal**, go to **File Blotter / Concern** (`FR-04`), fill out the incident details, and click **Submit Incident Report**.


* Switch to the **Staff / Admin Portal** → **Blotter & Lupon Log** (`FR-09`) and click **Schedule / Update** to assign a Lupon mediation schedule or update the case status.





---

## Functional Requirements Checklist

(Note: Clicking **Proposal Checklist** in the top-right navigation bar also opens an interactive requirement verification overlay inside the prototype.)

| Req. ID | Proposed Functional Requirement | Corresponding Screen / Section in Prototype |
| --- | --- | --- |
| **FR-01** | **Resident Portal Dashboard & Quick Services** | **Resident Portal → Resident Home** (Welcome banner, Quick E-Services cards, *My Recent Document Requests* summary, and *24/7 Barangay & QC Hotlines* panel)

 |
| **FR-02** | **Online Document / Certificate Request Form** | **Resident Portal → Request Document** (3-step wizard: *1. Select Document* with fees/processing times/requirements, *2. Applicant Details*, and *3. Confirmation & Slip*)

 |
| **FR-03** | **Real-Time Document Request Status Tracker** | **Resident Portal → Track My Requests** (Reference number search bar, claiming method details, staff remarks, and 4-stage visual progress tracker)

 |
| **FR-04** | **Online Blotter & Community Concern Filing** | **Resident Portal → File Blotter / Concern** (Incident report & Katarungang Pambarangay/Lupon mediation submission form alongside *My Filed Blotter Records*)

 |
| **FR-05** | **Barangay Advisories, Programs & Ordinances** | **Resident Portal → Announcements & Hotlines** (Categorized official advisories covering Health & Social Services, Public Safety & Ordinances, and Infrastructure)

 |
| **FR-06** | **Staff / Admin Operations Dashboard** | **Staff / Admin Portal → Admin Dashboard** (KPI cards for *Registered Inhabitants (RBI)*, *Pending Doc Requests*, *Active Lupon/Blotter*, and *Certificates Issued*; *Recent Document Requests Queue*; and *Sectoral Registry Summary*)

 |
| **FR-07** | **Document Request Processing & Issuance Queue** | **Staff / Admin Portal → Document Requests** (Status-filterable request table with **Process / Update** action buttons to verify, approve, or mark requests *Ready for Pickup* / *Released*)

 |
| **FR-08** | **Registry of Barangay Inhabitants (RBI) Profiling** | **Staff / Admin Portal → Resident Profiling (RBI)** (Searchable and Purok-filterable resident masterlist with sector tags, **View** profile action, and **+ Register New Resident** button)

 |
| **FR-09** | **Katarungang Pambarangay & Blotter Log** | **Staff / Admin Portal → Blotter & Lupon Log** (Case tracking table displaying parties involved, complaint nature, mediation/hearing schedules, status badges, and **Schedule / Update** actions)

 |

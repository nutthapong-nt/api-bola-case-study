# Case Study: From Frontend Timeout to Excessive Data Exposure (BOLA)

**Vulnerability Type:** Broken Object Level Authorization (BOLA) / Excessive Data Exposure
**Discovery Date:** 2023 Jan
**Vendor Status:** Bankrupt / Systems Decommissioned

---

## ⚠️ Crucial Disclaimer

This repository contains a post-mortem analysis of a security vulnerability in a legacy application belonging to a now-defunct insurance provider.

1. **Educational Purpose:** This information is published solely for educational purposes to highlight common API architectural flaws.
2. **No Real Data:** All endpoint URLs have been obfuscated. All JSON response data shown in this report is **entirely mocked/faked**. No real Personal Identifiable Information (PII) is hosted or disclosed here.
3. **Responsible Disclosure:** An attempt was made to contact the vendor at the time of discovery (3 years ago). No response was received.
4. **Zero Risk:** As the vendor is bankrupt and the systems are permanently offline, this vulnerability cannot be exploited.

---

## Executive Summary

While investigating severe performance issues in an insurance mobile application, a critical backend security flaw was discovered. An aggressive timeout configuration on a primary inquiry endpoint masked a deeper issue: a secondary `GET` endpoint lacked proper authorization filters. This allowed poorly authenticated request to retrieve a massive dataset of insurance policies belonging to users without standard national IDs (e.g., foreign nationals).

## 1. The Initial Symptom: The Timeout

As a legitimate customer attempting to view my policy, the mobile application would consistently hang and fail to load data.

To debug this poor user experience, I inspected the network traffic using Postman to isolate the API calls from the mobile frontend. I identified the primary endpoint used for querying policy details:

**Endpoint A (The "Specific Query"):**
`POST .../enquiry/TH`

Upon inspecting the response headers from this server, I discovered an unusually aggressive configuration:

```http
keep-alive: timeout=2, max=500

```

The backend was instructing the client to drop the connection after only 2 seconds. However, the backend database query frequently took longer than 2 seconds to execute.

**The UX Failure:** The mobile app obeyed the timeout and dropped the connection before the server could respond, resulting in a permanent failure state for the end user.

## 2. The Vulnerability: Persistent State & "Ghost" Queries

The critical flaw wasn't just in one endpoint, but in how the server handled session state across two different requests.

### The Attack Vector

I discovered that the backend maintained a **stateful session** based on the last query attempted, even if that query technically "failed" or timed out.

**Step 1: The Trigger (Endpoint A)**
I sent a manual POST request with an empty identifier to the inquiry endpoint.

* **Request:** `POST .../enquiry/TH`
* **Payload:** `{"id_card": ""}`
* **Result:** **TIMEOUT.** The server did not respond within the 2-second limit.

**Step 2: The Retrieval (Endpoint B)**
Immediately after the timeout, I called the list endpoint.

* **Request:** `GET .../policy/TH`
* **Result:** **SUCCESS (200 OK).**

### The Logic Flaw

Even though the connection for Step 1 was dropped (timed out), the server had already **accepted** the empty string input and updated the user's session state on the backend.

1. **State Contamination:** The server set the internal `Session.Current_Filter` to `""` (empty string).
2. **No Rollback:** When the request timed out, the server did not revert this state.
3. **Unchecked Retrieval:** When Endpoint B was called, it simply looked at `Session.Current_Filter`, saw it was empty (which interpreted as "match all non-standard IDs"), and returned the data.

## 3. The Impact: Excessive Data Exposure

By exploiting this "Ghost State," I was able to retrieve a dataset that should never have been accessible. The query `id_card = ""` did not return "no results" or an error; it matched a specific subset of users in the database.

**Data Exposed:**
The JSON response contained sensitive policy details for individuals who lacked a standard 13-digit National ID. This effectively exposed the personal data of:

* Foreign nationals (using Passport IDs).
* Migrant workers.
* Users with incomplete registration data.

### Mocked Response Sample

*(Note: Data is recreated/mocked. No real PII is shown.)*

```json
[
  {
    "policyNumber": "000000000000000",
    "policyNumberCom": null,
    "refNo": null,
    "titleName": "MR.",
    "firstName": "00000",
    "lastName": "0000",
    "citizenId": "",
    "carLicense": "000-0000                 ",
    "carProvince": "กรุงเทพมหานคร",
    "suminsure": null,
    "productCode": "MO",
    "packageCode": "C",
    "productDesc": "ประกันภัยรถยนต์ภาคบังคับ (พ.ร.บ.)",
    "campaignCode": "MOC",
    "campaignName": "",
    "effectiveDate": 1682442000000,
    "expiryDate": 1714064400000,
    "findFlag": "Y",
    "plcParrd": null,
    "source": "-",
    "destination": "-",
    "period": null,
    "travelBy": "-",
    "travellerNum": null,
    "medicalFee": null,
    "notificationNo": null,
    "readFlag": null,
    "planType": null,
    "pattern": null,
    "cover": null,
    "monthDesc": "12 เดือน",
    "month": 12,
    "isShortTerm": false,
    "comEffectiveDate": null,
    "comExpiryDate": null,
    "assethouseNo": null,
    "buildingInsure": null,
    "furnitureInsure": null,
    "customerNo": null,
    "policyNumberFormat": "00-0-0000000-00000",
    "policyNumberFormatCom": null,
    "comEffectiveDateSrt": "",
    "comExpiryDateSrt": "",
    "effectiveDateSrt": "26/4/2566",
    "expiryDateSrt": "26/4/2567",
    "$$hashKey": "object:000"
  },
  ...
]
```

## 4. Technical Root Cause Analysis

This vulnerability is a compound failure:

1. **Improper Input Validation:** The system allowed `""` (empty string) to be processed as a valid search criteria instead of rejecting it as `400 Bad Request`.
2. **State Management Failure:** The application committed the search criteria to the session *before* successfully completing the transaction. When the transaction timed out, the "dirty" state remained.
3. **Broken Object Level Authorization (BOLA):** Endpoint B trusted the session state implicitly without verifying if the current user (me) was actually authorized to view the data of the target group (foreigners).

---

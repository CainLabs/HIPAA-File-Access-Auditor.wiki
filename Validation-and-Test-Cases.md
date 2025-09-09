Here is a structured test plan to ensure your script is fully functional. This requires a lab environment, which can be easily built using a couple of virtual machines.

---
### **Phase 1: Environment Setup (Skip if you used the 'Setting Up the Test Lab Environment' page)**

1.  **Active Directory:**
    * Create two security groups: `ClinicalStaff` and `Marketing`.
    * Create three test users:
        * **`Alice`**: Make her a member of `ClinicalStaff`.
        * **`Bob`**: Make him a member of `Marketing`.
        * **`Charlie`**: Make him a member of no groups.

2.  **File Server (Test Machine):**
    * Create a root folder: `C:\TestData\`
    * Inside, create two subfolders: `C:\TestData\PHI-Records` and `C:\TestData\General-Docs`.
    * Inside `PHI-Records`, create a text file named `PatientFile.txt`.
    * Inside `General-Docs`, create a text file named `PublicInfo.txt`.

3.  **Permissions & Auditing:**
    * On the `PHI-Records` folder, give the `ClinicalStaff` group "Modify" permissions.
    * On the same `PHI-Records` folder, configure the **Auditing** entry (SACL) exactly as described in the `README.md` (for `Everyone`, `Success`, `Full control`).
    * Ensure the **Global Audit Policy** ("Audit File System") is active on this machine (our script's pre-flight check will also verify this).

---
### **Phase 2: Test Case Design**

Here are the specific scenarios to run. For each test, perform the user action, then run your script from an administrative account.

**Test Case 1: The "Normal Operation" Baseline**
* **Action:** During normal business hours, log in as **`Alice`**. Open, edit, and save `C:\TestData\PHI-Records\PatientFile.txt`.
* **Script Parameters:**
    * `-Path "C:\TestData\PHI-Records"`
    * `-AuthorizedGroups "ClinicalStaff"`
* **Expected Outcome:** The script runs and outputs the message: "Analysis complete. No suspicious activity found." No CSV report is generated.

**Test Case 2: The "After-Hours Access" Anomaly**
* **Action:** Change the system clock on the file server to be outside your script's defined business hours (e.g., 11:00 PM). Log in as **`Alice`**. Open and save `PatientFile.txt`.
* **Script Parameters:** Same as above.
* **Expected Outcome:** The script generates a CSV report containing one entry for `Alice`'s access, with the `ReasonForFlag` as **"After-Hours Access"**.

**Test Case 3: The "Unauthorized User" Anomaly**
* **Action:** During business hours, log in as **`Bob`** (the Marketing user). You may need to grant `Bob` basic read access to the file to perform the test. Open `PatientFile.txt`.
* **Script Parameters:** Same as above.
* **Expected Outcome:** The script generates a CSV report containing one entry for `Bob`'s access, with the `ReasonForFlag` as **"Unauthorized User"**.

**Test Case 4: The "Compound Anomaly"**
* **Action:** Outside of business hours, log in as **`Charlie`**. Grant him temporary read access to open `PatientFile.txt`.
* **Script Parameters:** Same as above.
* **Expected Outcome:** The script generates a CSV report for `Charlie` with the `ReasonForFlag` as **"After-Hours Access; Unauthorized User"**.

**Test Case 5: The "Negative Control"**
* **Action:** During business hours, log in as **`Alice`**. Open and save the file in the *unmonitored* folder: `C:\TestData\General-Docs\PublicInfo.txt`.
* **Script Parameters:** Same as above.
* **Expected Outcome:** The script runs and finds no suspicious activity. It should not report on access to this file.

---
### **Phase 3: Execution & Validation**

For each test case, run the script and validate two things:
1.  The console output matches the expected outcome.
2.  The generated CSV report (if any) is accurate in its content and reason for flagging.